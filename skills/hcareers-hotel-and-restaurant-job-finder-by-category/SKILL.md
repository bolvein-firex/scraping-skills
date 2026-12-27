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
| `mode` | string | yes | search | What to fetch. `search` browses or searches with the filters; `allJobs` walks the source's full open-job index; `byUrls` fetches specific job postings; `employers` reads Hcareers… |
| `source` | string | no | hcareers | Which hospitality job board to read. Choose 'auto' in mode=byUrls to route a mixed list of pasted URLs to each board automatically. |
| `keywords` | string | no |  | Free-text search terms (job title, skill, employer/brand name). Leave empty to browse by category/state/brand/filters. |
| `location` | string | no |  | City, state/province, region or country to search near (e.g. `New York, NY`, `Miami Beach`, `London`, `United Arab Emirates`). |
| `state` | string | no |  | Restrict to a US state or Canadian province (Hcareers, CoolWorks, Poached and Hospitality Online; Hozpitality uses country pages). |
| `category` | string | no |  | Restrict to a hospitality job category. Hcareers categories use the site's own taxonomy; Poached categories match its job-card sections; CoolWorks, Hospitality Online and… |
| `brand` | string | no |  | Restrict to jobs at properties of a hotel brand or group. Hcareers uses its brand filter; other sources match the employer/brand name. |
| `remoteOnly` | boolean | no | false | Only remote-eligible positions. On Hcareers without other filters this uses the site's dedicated remote list; elsewhere it keeps records marked remote. |
| `employmentTypes` | array | no | [] | Keep only jobs matching one of the selected employment types (matched across each source's full-time/part-time/seasonal/contract labels). |
| `minPay` | integer | no |  | Keep jobs whose posted minimum pay is at least this amount (in the source's posted currency and period). Jobs without posted pay pass through, per the actor's filter convention. |
| `maxPay` | integer | no |  | Keep jobs whose posted maximum pay is at most this amount (in the source's posted currency and period). Jobs without posted pay pass through, per the actor's filter convention. |
| `jobUrls` | array | no | [] | Direct job posting URLs (or Hcareers numeric job IDs), e.g. `https://www.hcareers.com/jobs/4239412-bell-person`, `https://poachedjobs.com/jobs/...`… |
| `employerUrls` | array | no | [] | Hcareers employer profile URLs or slugs, e.g. `https://www.hcareers.com/omni-hotels-resorts` or `grand-casinos`. |
| `includeEmployerJobs` | boolean | no | true | Also collect each employer's open job postings beside its profile (mode=employers, source=hcareers). |

3 more optional fields on the Actor's Input tab.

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
