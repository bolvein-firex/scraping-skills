---
name: meta-careers-jobs-teams-and-compensation-tracker
description: "Search Meta's careers portal by keyword, team, sub-team, technology, office, employment type or remote status. Get full job descriptions, qualifications, locations, posted dates, compensation ranges and new/closed job change tracking without cookies. Output fields: title, teams, locationNames, datePosted, compensationMinimum and more, as JSON rows. Use it for requests like \"Meta careers jobs, teams\", or a CSV/JSON export of public Meta data."
---

# Meta Careers Jobs, Teams & Compensation Tracker

Search Meta's careers portal by keyword, team, sub-team, technology, office, employment type or remote status. Get full job descriptions, qualifications, locations, posted dates, compensation ranges and new/closed job change tracking without cookies.

- Actor: https://apify.com/crawlyth-forge/meta-careers-scraper (ID `crawlyth-forge~meta-careers-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/meta-careers-jobs-teams-and-compensation-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Track Meta AI roles without checking every tab](https://www.youtube.com/shorts/0DqDf3-CNFM)

## When to use

Use this skill when the user wants:

- Meta careers jobs, teams
- a repeatable export of public Meta data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `teams`: Teams
- `locationNames`: Location Names
- `employmentType`: Employment Type
- `datePosted`: Date Posted
- `compensationMinimum`: Compensation Minimum
- `compensationCurrency`: Compensation Currency
- `changeType`: Change Type
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Search scans Meta's careers portal with filters, Job details looks up specific job IDs or URLs, and Change tracking compares the current result set with the… |
| `searchQuery` | string | no |  | Keyword searched across job titles and descriptions, for example `software engineer`, `data scientist` or `product manager` (mode=search or changes). |
| `teams` | array | no | [] | Keep jobs from one or more Meta teams. Empty means every team (mode=search or changes). |
| `subTeams` | array | no | [] | Keep jobs from one or more sub-teams. Empty means every sub-team (mode=search or changes). |
| `technologies` | array | no | [] | Keep jobs attached to one or more Meta products or technologies. Empty means all products (mode=search or changes). |
| `locations` | array | no | [] | Keep jobs in one or more Meta offices. Remote entries are listed explicitly; empty means every office (mode=search or changes). |
| `employmentTypes` | array | no | [] | Keep full-time, internship or short-term roles. Empty means every employment type (mode=search or changes). |
| `remoteOnly` | boolean | no | false | Keep only jobs that can be done remotely somewhere (mode=search or changes). |
| `sortBy` | string | no | relevance | Order of the job list. Relevance follows Meta's default ranking; Newest puts the most recently posted jobs first. |
| `jobIdsOrUrls` | array | no | [] | Meta job IDs or job detail URLs, for example `1510642494269521` or `https://www.metacareers.com/profile/job_details/1510642494269521/` (mode=jobDetails). |
| `includeDetails` | boolean | no | true | Open each job's detail page for the full description, responsibilities, qualifications, posted date, employment type, reference code and compensation. |
| `offset` | integer | no | 0 | Skip this many matching jobs before emitting rows. Use with Max items to page through a large result set (mode=search). |
| `maxItems` | integer | no | 50 | Hard cap on emitted job or change rows. |
| `maxConcurrency` | integer | no | 4 | Simultaneous detail requests when full details are enabled. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "maxConcurrency": 2,
  "mode": "search",
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~meta-careers-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~meta-careers-scraper/runs" \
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
