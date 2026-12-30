---
name: google-jobs-vertical-pay-bands-highlights-and-apply-routes
description: "Search Google's Jobs vertical by keyword, place, country and language. Export parsed salary bands, employer logos, remote and no-degree flags, Google's qualification/responsibility/benefit highlights, and every apply option with its real URL. Output fields: title, employerName, salary, salaryMin, salaryMax and more, as JSON rows. Use it for requests like \"Google jobs vertical\", or a CSV/JSON export of public Google data."
---

# Google Jobs Vertical: Pay Bands, Highlights & Apply Routes

Search Google's Jobs vertical by keyword, place, country and language. Export parsed salary bands, employer logos, remote and no-degree flags, Google's qualification/responsibility/benefit highlights, and every apply option with its real URL.

- Actor: https://apify.com/xyrelith-data/google-jobs-scraper (ID `xyrelith-data~google-jobs-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-jobs-vertical-pay-bands-highlights-and-apply-routes/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google jobs vertical
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `jobId`: Job ID
- `title`: Title
- `employerName`: Employer
- `location`: Location
- `salary`: Salary as shown
- `salaryMin`: Min
- `salaryMax`: Max
- `salaryPeriod`: Period
- `postedAt`: Posted (approx.)
- `source`: Via
- `remote`: Remote
- `applyUrl`: Apply URL

All 17 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Search Google Jobs, or parse Google Jobs search/share URLs you already have. |
| `searchQueries` | array | no |  | Job titles, skills or phrases. Each query is searched in every location. Example: software engineer, registered nurse, data analyst. |
| `locations` | array | no |  | Cities, regions or countries added to each search as 'jobs near ...'. Leave empty to search the whole country selected below. |
| `gl` | string | no | us | Country market for the search (Google's gl parameter). Also steers the proxy exit country. Google Jobs is not available in every market. |
| `hl` | string | no | auto | Language Google uses for the interface and for Google's own filter labels (hl parameter). Keep 'Same as country' for non-English markets: forcing English there often returns no… |
| `radiusKm` | integer | no | 0 | Best-effort radius hint appended to the search phrase. Google Jobs has no true radius parameter, so treat it as a hint, not a hard boundary. 0 disables it. |
| `datePosted` | string | no | any | Keep jobs posted in this window. Google renders the age on each card; the actor also checks the computed date before keeping a row. |
| `jobType` | string | no | any | Keep only full-time, part-time, contractor, internship or temporary roles. Rows whose employment type is unknown pass through. |
| `remoteOnly` | boolean | no | false | Keep jobs Google tags as remote or work from home, or whose location is Anywhere/Remote. |
| `noDegreeOnly` | boolean | no | false | Keep jobs where Google's 'No degree mentioned' tag is present, or whose description names no degree requirement. |
| `company` | string | no |  | Optional employer name. Added to the search and checked against each row's employer. |
| `maxItems` | integer | no | 50 | Maximum rows to save across all queries, locations and filter slices. |
| `fanOut` | boolean | no | true | Google shows about 10 jobs per search. When enabled and maxJobs is above 10, the actor repeats the search with Google's filter phrases (date, job type, remote, no degree) and… |
| `maxSearchesPerQuery` | integer | no | 10 | Upper bound on the filter slices fetched for each query when fan-out is on. Higher values find more jobs and use more SERP requests. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "software engineer"
  ],
  "locations": [
    "Austin, TX"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-jobs-scraper/runs" \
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
