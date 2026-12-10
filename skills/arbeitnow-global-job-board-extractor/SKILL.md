---
name: arbeitnow-global-job-board-extractor
description: "Collect current Arbeitnow job listings worldwide, filtered by keyword, category tag or remote-only status, with company, location and job type for each role. Output fields: title, company, location, remote, jobTypes and more, as JSON rows. Use it for requests like \"Arbeitnow global job board scraper\", or a CSV/JSON export of public Arbeitnow data."
---

# Arbeitnow Global Job Board Extractor

Collect current Arbeitnow job listings worldwide, filtered by keyword, category tag or remote-only status, with company, location and job type for each role.

- Actor: https://apify.com/vexaloom-labs/arbeitnow-global-job-board-extractor (ID `vexaloom-labs~arbeitnow-global-job-board-extractor`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/arbeitnow-global-job-board-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put growth roles in one sheet](https://www.youtube.com/shorts/PzTPHQU9U8g)

## When to use

Use this skill when the user wants:

- Arbeitnow global job board scraper
- a repeatable export of public Arbeitnow data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `company`: Company
- `location`: Location
- `remote`: Remote
- `jobTypes`: Job Types
- `postedAt`: Posted At
- `applyUrl`: Apply Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | Choose how to find jobs. Search uses Arbeitnow's own search and filters; By URLs reads the exact listing pages you paste. |
| `searchQuery` | string | no |  | Keyword matched by Arbeitnow's search across job title, company and description (e.g. "python developer", "data engineer", "sales"). |
| `category` | string | no | any | Use one of Arbeitnow's own topic, city or collection pages, such as Python, Berlin, Remote, Visa sponsorship or English speaking. Choose 'Any' for no category filter. |
| `tags` | array | no |  | Keep jobs carrying every tag listed here (case-insensitive), e.g. ["Software Development", "Remote"]. Tags are Arbeitnow's category/tech labels, not free-text keywords. |
| `companies` | array | no |  | Keep jobs from these companies. Accepts company names, company slugs or company page URLs, e.g. ["Zattoo", "`https://www.arbeitnow.com/jobs/companies/n8n"].` Any match is kept. |
| `location` | string | no |  | Keep jobs whose location text contains this phrase (case-insensitive), e.g. "Berlin", "Munich" or "Germany". Leave blank for any location. |
| `urls` | array | no |  | Used only in 'Scrape these job URLs' mode. Paste full Arbeitnow job links, e.g. `https://www.arbeitnow.com/jobs/companies/zattoo/senior-backend-engineer-python-berlin-435689.` |
| `remote` | boolean | no | false | Only return jobs that Arbeitnow flags as remote. Arbeitnow's flag is sparse; the Remote category also finds jobs whose location or title says remote. |
| `jobTypes` | array | no |  | Keep jobs whose employment labels contain any of these phrases, e.g. ["Full Time"], ["Internship"], ["Werkstudent"], ["Freelance"]. Leave empty for all types. |
| `datePosted` | string | no | 7d | Arbeitnow's feed holds roughly the last seven days of jobs. Choose a shorter window for fresher listings. |
| `sortBy` | string | no | newest | Newest returns the most recently posted jobs first. Relevance uses Arbeitnow's keyword ranking when a search query is set. |
| `includeDetails` | boolean | no | false | Open each selected job page to add the company logo, expiry date, employment type and curated benefits (visa sponsorship, relocation, English-friendly). Slower but richer. |
| `maxItems` | integer | no | 50 | Stop after this many matching jobs. The whole current feed is about 5,900 jobs; larger runs take longer and read more pages. |

Example (`references/example-input.json`):

```json
{
  "searchQuery": "python developer",
  "maxItems": 25,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~arbeitnow-global-job-board-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~arbeitnow-global-job-board-extractor/runs" \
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
