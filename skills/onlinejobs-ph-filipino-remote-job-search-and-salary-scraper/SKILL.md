---
name: onlinejobs-ph-filipino-remote-job-search-and-salary-scraper
description: "Scrape OnlineJobs.ph remote Filipino jobs by keyword, category, skill, pay or date. Get full descriptions, parsed salary, hours, employer details and application links, with pagination and new-job monitoring. Output fields: title, employerName, salaryText, salaryMonthlyMinPhp, salaryMonthlyMaxPhp and more, as JSON rows. Use it for requests like \"OnlineJobs.ph filipino remote job search scraper\", or a CSV/JSON export of public OnlineJobs.ph data."
---

# OnlineJobs.ph Filipino Remote Job Search & Salary Scraper

Scrape OnlineJobs.ph remote Filipino jobs by keyword, category, skill, pay or date. Get full descriptions, parsed salary, hours, employer details and application links, with pagination and new-job monitoring.

- Actor: https://apify.com/crawlyth-forge/online-jobs-ph-scraper (ID `crawlyth-forge~online-jobs-ph-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/onlinejobs-ph-filipino-remote-job-search-and-salary-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- OnlineJobs.ph filipino remote job search scraper
- a repeatable export of public OnlineJobs.ph data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `employerName`: Employer Name
- `employmentType`: Employment Type
- `salaryText`: Salary Text
- `salaryMonthlyMinPhp`: Salary Monthly Min Php
- `salaryMonthlyMaxPhp`: Salary Monthly Max Php
- `hoursPerWeek`: Hours Per Week
- `postedDate`: Posted Date
- `skills`: Skills
- `jobUrl`: Job Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose a keyword search, fetch saved search/category URLs, or look up individual job IDs. |
| `searchQuery` | string | no | python | Mode=search. Keyword matched against job titles and descriptions. Leave empty to browse all jobs (optionally inside a category). |
| `searchUrls` | array | no | [] | Mode=url. OnlineJobs.ph job search or category URLs, e.g. `https://www.onlinejobs.ph/jobseekers/jobsearch?jobkeyword=seo` or `https://www.onlinejobs.ph/jobseekers/search/c/software.` |
| `jobIds` | array | no | [] | Mode=detail. Numeric job IDs or full job URLs, e.g. 1772726 or `https://www.onlinejobs.ph/jobseekers/job/web-developer-1772726.` |
| `category` | string | no | all | Mode=search. Restrict the keyword search to one OnlineJobs.ph top-level category. Use All categories for no restriction. |
| `employmentTypes` | array | no | [] | Only keep jobs with these work types. Leave empty for every type. Jobs without a stated type are kept. |
| `skills` | array | no | [] | Only keep jobs requiring all of these skills. Accepts skill names, IDs or paths, e.g. Wordpress, 583, or Software > .Net. Matching uses OnlineJobs.ph skill tags. |
| `excludeKeywords` | array | no | [] | Drop jobs whose title or description contains any of these words. Useful for filtering out roles you never want. |
| `postedWithinDays` | string | no | any | Only keep jobs posted within this many days. Jobs without a posting timestamp are kept. |
| `salaryMinMonthlyPhp` | integer | no |  | Only keep jobs whose parsed PHP pay reaches this monthly amount. Hourly, daily, weekly and yearly PHP pay is converted (160 hours, 22 days, 52/12 weeks per month). |
| `salaryMaxMonthlyPhp` | integer | no |  | Only keep jobs whose parsed PHP pay starts at or below this monthly amount. Uses the same conversion as the minimum. |
| `fetchDetails` | boolean | no | true | Open each job page for the full description, hours per week, updated date, exact work type and required skills. Turn off for a faster list-only run. |
| `onlyNewJobs` | boolean | no | false | Emit only job IDs that were not emitted by an earlier incremental run. State is stored in the actor's key-value store and capped at 5,000 IDs. |
| `resetNewJobsState` | boolean | no | false | Clear the saved job-ID history before an incremental run, so every current match is treated as new. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "maxPages": 1,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~online-jobs-ph-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~online-jobs-ph-scraper/runs" \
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
