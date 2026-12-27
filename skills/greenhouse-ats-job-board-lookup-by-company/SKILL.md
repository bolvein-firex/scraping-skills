---
name: greenhouse-ats-job-board-lookup-by-company
description: "Scrape roles from Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Personio, Teamtailor, BambooHR, Breezy HR, Pinpoint and Rippling by slug, URL, name or domain. Get pay, locations, departments, dates, descriptions and apply links. Output fields: source, title, companySlug, companyName, location and more, as JSON rows. Use it for requests like \"Greenhouse & ATS job board scraper\", or a CSV/JSON export of public Greenhouse data."
---

# Greenhouse & ATS Job Board Scraper: Open Roles by Company

Scrape roles from Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Personio, Teamtailor, BambooHR, Breezy HR, Pinpoint and Rippling by slug, URL, name or domain. Get pay, locations, departments, dates, descriptions and apply links.

- Actor: https://apify.com/dataspryva/greenhouse-ats-job-board-lookup-by-company (ID `dataspryva~greenhouse-ats-job-board-lookup-by-company`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/greenhouse-ats-job-board-lookup-by-company/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Greenhouse & ATS job board scraper
- a repeatable export of public Greenhouse data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `companySlug`: Company Slug
- `companyName`: Company Name
- `location`: Location
- `departments`: Departments
- `employmentType`: Employment Type
- `workplaceType`: Workplace Type
- `publishedAt`: Published At
- `updatedAt`: Updated At
- `applyUrl`: Apply Url
- `region`: Region

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | companyJobs | What to fetch: jobs from company boards, specific job URLs, or company board lookup. |
| `source` | string | no | auto | Which applicant-tracking platform the companies use. Auto detects the platform from pasted board or job URLs and uses Greenhouse for bare tokens, names and domains. |
| `companies` | array | no |  | Board tokens, board URLs, job URLs, company names or domains. Examples: "stripe", "instawork", "`https://job-boards.greenhouse.io/figma",` "`https://jobs.lever.co/wealthfront"…` |
| `jobUrls` | array | no |  | Full job-page URLs to fetch one by one across Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Personio, Teamtailor, BambooHR, Breezy HR or Pinpoint. |
| `searchQuery` | string | no |  | Keyword filter for job modes (title, company, location, department, office and description when content is on) or company directory text in mode=companySearch. |
| `titleKeywords` | array | no |  | Keep jobs whose title contains any of these words (case-insensitive). |
| `excludeTitleKeywords` | array | no |  | Drop jobs whose title contains any of these words (case-insensitive). |
| `locations` | array | no |  | Keep jobs whose location or office contains any of these words, e.g. Remote, London, New York. |
| `departments` | array | no |  | Keep jobs in departments that contain any of these words, e.g. Engineering, Sales. |
| `offices` | array | no |  | Keep jobs in offices that contain any of these words, e.g. London, New York, Remote. |
| `workplaceType` | string | no | any | Keep remote, hybrid or on-site roles. Jobs without a stated arrangement are dropped when this is not Any. |
| `employmentType` | string | no | any | Keep full-time, part-time, contract, internship, temporary, volunteer or other roles when the employer states it. |
| `publishedAfter` | string | no |  | Keep jobs first published on or after this date (YYYY-MM-DD). |
| `updatedAfter` | string | no |  | Keep jobs last updated on or after this date (YYYY-MM-DD). |

10 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "companies": [
    "airbnb"
  ],
  "maxItems": 25,
  "mode": "companyJobs",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~greenhouse-ats-job-board-lookup-by-company/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~greenhouse-ats-job-board-lookup-by-company/runs" \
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
