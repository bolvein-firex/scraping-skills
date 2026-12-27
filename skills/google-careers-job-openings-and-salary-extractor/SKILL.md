---
name: google-careers-job-openings-and-salary-extractor
description: "Extract Google Careers job openings by keyword, location, team, type, experience or degree. Get qualifications, responsibilities, salary, apply links, full pagination and monitor mode for new postings. Output fields: title, company, salaryMin, salaryMax, salaryCurrency and more, as JSON rows. Use it for requests like \"Google careers job openings scraper\", or a CSV/JSON export of public Google data."
---

# Google Careers Job Openings & Salary Extractor

Extract Google Careers job openings by keyword, location, team, type, experience or degree. Get qualifications, responsibilities, salary, apply links, full pagination and monitor mode for new postings.

- Actor: https://apify.com/crawlyth-forge/google-careers-jobs (ID `crawlyth-forge~google-careers-jobs`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-careers-job-openings-and-salary-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google careers job openings scraper
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `jobId`: Job Id
- `title`: Title
- `company`: Company
- `primaryLocation`: Primary Location
- `experienceLevel`: Experience Level
- `salaryMin`: Salary Min
- `salaryMax`: Salary Max
- `salaryCurrency`: Salary Currency
- `remoteEligible`: Remote Eligible
- `postedAt`: Posted At

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | `search` collects the current result set. `monitor` keeps a state record in the key-value store and emits only postings that were not emitted by an earlier run with the same… |
| `searchQuery` | string | no | software engineer | Free-text keyword matched against job titles and descriptions, e.g. `software engineer`, `data scientist`, `UX designer`. |
| `locations` | array | no | ["United States"] | City, region or country names accepted by Google Careers, e.g. `United States`, `London, UK`, `Bengaluru, India`. Multiple values are combined with OR. |
| `locationDistanceMiles` | integer | no |  | Optional radius around each location. Google's default is 50 miles; only sent when at least one location is set. |
| `remoteOnly` | boolean | no | false | Keep only postings marked remote eligible by Google Careers. |
| `sortBy` | string | no | relevance | Relevance (Google's default) or posting date, newest first. Monitor mode always uses date so the watermark stays valid. |
| `categories` | array | no | [] | Google job families. Multiple values are combined with OR. |
| `companies` | array | no | [] | Google organizations that publish roles on Google Careers. |
| `employmentTypes` | array | no | [] | Full-time, part-time, temporary or intern roles. |
| `experienceLevels` | array | no | [] | Google's career levels, from internships to director and above. |
| `degrees` | array | no | [] | Degree level accepted or pursued by the role. |
| `skills` | array | no | [] | Free-text skills matched by Google Careers, e.g. `python`, `kubernetes`, `figma`. Multiple values are combined with OR. |
| `maxItems` | integer | no | 100 | Hard cap on emitted records. Pagination continues until this cap or the end of the result set. |
| `monitorKey` | string | no |  | Optional namespace for monitor mode. Use different keys when you run several monitors with the same filters. Defaults to a hash of the filters. |

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-careers-jobs/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-careers-jobs/runs" \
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
