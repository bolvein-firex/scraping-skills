---
name: remoteok-job-board-tag-and-region-filter-tool
description: "Search RemoteOK's remote job board by keyword, tag, region, or salary range, or fetch jobs by direct URL, and get position, company, salary, tags, location, and apply link for each listing. Output fields: company, location, salaryMin, salaryMax, tags and more, as JSON rows. Use it for requests like \"RemoteOK job board tag\", or a CSV/JSON export of public RemoteOK data."
---

# RemoteOK Job Board Tag & Region Filter Tool

Search RemoteOK's remote job board by keyword, tag, region, or salary range, or fetch jobs by direct URL, and get position, company, salary, tags, location, and apply link for each listing.

- Actor: https://apify.com/dataspryva/remoteok-job-board-tag-and-region-filter-tool (ID `dataspryva~remoteok-job-board-tag-and-region-filter-tool`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/remoteok-job-board-tag-and-region-filter-tool/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your remote hiring sheet, ready to filter](https://www.youtube.com/shorts/f_fiQonRv2U)

## When to use

Use this skill when the user wants:

- RemoteOK job board tag
- a repeatable export of public RemoteOK data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `company`: Company
- `location`: Location
- `salaryMin`: Salary Min
- `salaryMax`: Salary Max
- `tags`: Tags
- `postedAt`: Posted At
- `url`: Url

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `searchQuery` | string | no | engineer | Free-text query matched against job title, company name, description, and tags (mode=search). Case-insensitive substring match. |
| `tag` | string | no | python | Single Remote OK tag. Use lowercase, hyphen-separated values (e.g. `python`, `rust`, `nextjs`, `typescript`, `vue3`, `gatsby`, `terraform`, `data-science`, `customer-support`). |
| `tags` | array | no | [] | List of Remote OK tags. The actor fetches each tag separately and merges results (jobs matching ANY of the tags). |
| `startUrls` | array | no | [] | Direct Remote OK job URLs, e.g. `https://remoteok.com/remote-jobs/remote-senior-backend-engineer-acme-12345`. |
| `region` | string | no | any | Filter jobs by region. Remote OK encodes worldwide jobs with a `digital nomad` tag and otherwise hints region via the `location` field. `any` returns all jobs. |
| `minSalary` | integer | no |  | Drop jobs whose published max salary is below this value. Jobs without a published salary are dropped only when this filter is set. |
| `maxSalary` | integer | no |  | Drop jobs whose published min salary is above this value. |
| `postedSinceDays` | integer | no |  | Only emit jobs posted within the last N days. Leave blank for no time filter. |
| `salaryOnly` | boolean | no | false | Drop jobs that do not publish a salary range. |
| `containsKeyword` | string | no |  | Extra substring filter applied to the job title, company name, and description (case-insensitive). |
| `enrichDetails` | boolean | no | false | Fetch each emitted job's page once to add the salary range, applicant location restrictions, valid-through date, employment type, industry, benefits, and work hours. |
| `maxItems` | integer | no | 50 | Hard cap on emitted records. Remote OK's feed returns ~100 latest jobs per tag; combining tags or no filter rarely exceeds 600. |

Example (`references/example-input.json`):

```json
{
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 50, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~remoteok-job-board-tag-and-region-filter-tool/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~remoteok-job-board-tag-and-region-filter-tool/runs" \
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
