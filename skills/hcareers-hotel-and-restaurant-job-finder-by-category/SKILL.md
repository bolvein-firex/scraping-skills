---
name: hcareers-hotel-and-restaurant-job-finder-by-category
description: "Scrape hospitality jobs from Hcareers, Poached, CoolWorks, Hospitality Online and Hozpitality by keyword, location, category, brand or pay. Returns full descriptions, pay, employment types, employer details and apply links. Output fields: source, title, employer, location, category and more, as JSON rows. Use it for requests like \"Global hospitality job\", or a CSV/JSON export of public Hcareers data."
---

# Global Hospitality Job Finder: Hcareers, Poached & More

Scrape hospitality jobs from Hcareers, Poached, CoolWorks, Hospitality Online and Hozpitality by keyword, location, category, brand or pay. Returns full descriptions, pay, employment types, employer details and apply links.

- Actor: https://apify.com/dataspryva/hcareers-hotel-and-restaurant-job-finder (ID `dataspryva~hcareers-hotel-and-restaurant-job-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/hcareers-hotel-and-restaurant-job-finder-by-category/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find hotel leads from public job listings](https://www.youtube.com/shorts/EHgzKl4Rzzw)

## When to use

Use this skill when the user wants:

- Global hospitality job
- a repeatable export of public Hcareers data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `employer`: Employer
- `location`: Location
- `category`: Category
- `employmentType`: Employment Type
- `payRange`: Pay Range
- `jobUrl`: Job Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. |
| `keywords` | string | no |  | Free-text search terms (job title, skill, employer/brand name). Leave empty to browse by category/state/brand only. (mode=search) |
| `location` | string | no |  | City, region, or landmark to search near (e.g. `New York, NY`, `Miami Beach`). (mode=search) |
| `state` | string | no |  | Restrict to a US state or Canadian province. Oregon, Puerto Rico and Quebec are kept for older saved tasks; they have no current Hcareers postings. (mode=search) |
| `category` | string | no |  | Restrict to a specific hospitality job category. (mode=search) |
| `brand` | string | no |  | Restrict to jobs at properties of a specific hotel brand or group. (mode=search) |
| `remoteOnly` | boolean | no | false | Only remote-eligible positions. On its own this uses Hcareers' dedicated remote list; combined with other filters it keeps only remote matches of the combined search. (mode=search) |
| `employmentTypes` | array | no | [] | Keep only jobs whose listing badges match one of the selected types. (mode=search) |
| `jobUrls` | array | no | [] | Direct Hcareers job posting URLs or job IDs, e.g. `https://www.hcareers.com/jobs/4239412-bell-person` or `4239412`. |
| `employerUrls` | array | no | [] | Hcareers employer profile URLs or slugs, e.g. `https://www.hcareers.com/omni-hotels-resorts` or `grand-casinos`. |
| `includeEmployerJobs` | boolean | no | true | Also collect each employer's open job postings beside its profile. (mode=employers) |
| `fetchFullDescription` | boolean | no | true | In mode=search, visit each job's detail page for the full description, pay, apply link, photos and property profile. Always on for mode=allJobs and mode=byUrls. (mode=search) |
| `updatedSince` | string | no |  | Optional cutoff for incremental runs — a date `2026-10-11` or a full timestamp `2026-10-11T08:30:00`. Only jobs whose Hcareers index entry changed on/after it are returned. |
| `maxItems` | integer | no | 24 | Hard cap on emitted records (jobs plus employer profiles). |

Example (`references/example-input.json`):

```json
{
  "keywords": "chef",
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 24, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~hcareers-hotel-and-restaurant-job-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~hcareers-hotel-and-restaurant-job-finder/runs" \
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
