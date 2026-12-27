---
name: remotive-remote-job-listings-extractor
description: "Search remote jobs across Remotive, RemoteOK, We Work Remotely, Himalayas, Jobicy and Working Nomads by keyword, category, location, type, seniority, skills or recency, or look up jobs by ID or URL. Get company, salary, tags, dates, full descriptions and apply links. Output fields: title, source, companyName, category, salary and more, as JSON rows. Use it for requests like \"Remotive, RemoteOK\", or a CSV/JSON export of public Remotive, data."
---

# Remotive, RemoteOK & WWR Remote Job Finder

Search remote jobs across Remotive, RemoteOK, We Work Remotely, Himalayas, Jobicy and Working Nomads by keyword, category, location, type, seniority, skills or recency, or look up jobs by ID or URL. Get company, salary, tags, dates, full descriptions and apply links.

- Actor: https://apify.com/dataspryva/remotive-remote-job-listings-extractor (ID `dataspryva~remotive-remote-job-listings-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/remotive-remote-job-listings-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put open source roles in one hiring sheet](https://www.youtube.com/shorts/AjZAnkYAjJE)

## When to use

Use this skill when the user wants:

- Remotive, RemoteOK
- a repeatable export of public Remotive, data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `source`: Source
- `companyName`: Company Name
- `category`: Category
- `location`: Location
- `jobType`: Job Type
- `salary`: Salary
- `publicationDate`: Publication Date
- `jobUrl`: Job Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `source` | string | no | remotive | Which remote job board to read. Choose 'auto' to detect the board from a pasted job URL. |
| `mode` | string | no | browse | Browse the catalog, search with a keyword, or look up specific jobs by ID or URL. Every mode accepts the shared filters. |
| `query` | string | no |  | Keyword matched against job titles, companies, descriptions, categories and tags. Leave blank to browse. Old inputs that use 'search' or 'keyword' still work. |
| `jobIds` | array | no | [] | Job IDs, slugs or full job URLs to resolve when Mode is 'Look up jobs by ID or URL'. Accepts mixed boards and removes duplicates. |
| `category` | string | no |  | Keep jobs from one category or industry. Remotive categories are listed; other boards accept their own category, industry or tag labels. |
| `location` | string | no |  | Keep jobs open to this candidate country or region, e.g. USA, Europe, Worldwide, Germany, United Kingdom. Works across all boards. |
| `jobType` | string | no |  | Keep one employment type. Legacy labels such as Full-time, full_time and Full Time are accepted. |
| `seniority` | string | no |  | Keep one career level. Legacy labels such as Midweight, Director and Any are mapped automatically. |
| `language` | string | no |  | Keep listings written in one language (Remotive). Use an ISO 639-1 code such as en, de, fr, es, pt or ja. |
| `skills` | array | no | [] | Keep jobs tagged with these skills, e.g. python, react, sql. Combine with 'Skill matching' to require any or all of them. |
| `skillMatch` | string | no | any | Return jobs that match any listed skill, or only jobs that carry every listed skill. |
| `postedWithinDays` | integer | no | 0 | Keep jobs published within this many days. 0 disables the filter. |
| `salaryDisclosedOnly` | boolean | no | false | Keep only listings that show a salary range. |
| `excludeKeywords` | array | no | [] | Drop jobs whose title or company contains any of these words, e.g. senior, manager, commission. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~remotive-remote-job-listings-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~remotive-remote-job-listings-extractor/runs" \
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
