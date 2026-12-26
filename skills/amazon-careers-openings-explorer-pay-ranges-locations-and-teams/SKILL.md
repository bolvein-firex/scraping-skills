---
name: amazon-careers-openings-explorer-pay-ranges-locations-and-teams
description: "Scrape every open Amazon, AWS, Twitch and subsidiary role from amazon.jobs. Filter by country, state, city, category, business unit, team, schedule and age, with full descriptions, qualifications, every location and published pay ranges. Output fields: title, companyName, salaryMin, salaryMax, salaryCurrency and more, as JSON rows. Use it for requests like \"Amazon careers openings explorer\", or a CSV/JSON export of public Amazon data."
---

# Amazon Careers Openings Explorer: Pay Ranges, Locations & Teams

Scrape every open Amazon, AWS, Twitch and subsidiary role from amazon.jobs. Filter by country, state, city, category, business unit, team, schedule and age, with full descriptions, qualifications, every location and published pay ranges.

- Actor: https://apify.com/xyrelith-data/amazon-jobs-scraper (ID `xyrelith-data~amazon-jobs-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/amazon-careers-openings-explorer-pay-ranges-locations-and-teams/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Amazon careers openings explorer
- a repeatable export of public Amazon data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `companyName`: Company Name
- `businessCategory`: Business Category
- `scheduleType`: Schedule Type
- `normalizedLocation`: Normalized Location
- `postedDate`: Posted Date
- `salaryMin`: Salary Min
- `salaryMax`: Salary Max
- `salaryCurrency`: Salary Currency
- `jobUrl`: Job Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Search the live Amazon.jobs index, or fetch exact jobs by numeric ID / URL. |
| `keywords` | array | no | ["software engineer"] | One Amazon.jobs search per keyword (title and description text). Leave empty to scan every open job that matches the filters below. |
| `jobIds` | array | no | [] | Amazon numeric job IDs or amazon.jobs job URLs (mode=jobDetails). Examples: 10573768 or `https://www.amazon.jobs/en/jobs/10573768/software-engineer-i.` |
| `countries` | array | no | [] | Keep jobs in these countries (ISO3). Leave empty for all countries. |
| `states` | array | no | [] | Keep jobs in these normalized state or region names, exactly as Amazon writes them (e.g. Washington, Bavaria, Karnataka, Ontario). Leave empty for all states. |
| `cities` | array | no | [] | Keep jobs in these city names, exactly as Amazon writes them (e.g. Seattle, Bengaluru, London). Leave empty for all cities. |
| `locationQuery` | string | no |  | A city or place name used for a radius search, e.g. Seattle, Berlin or San Francisco, CA. Resolved to coordinates through Amazon.jobs' public location service; falls back to exact… |
| `radiusKm` | integer | no | 50 | Radius around locationQuery, in kilometres. Ignored when locationQuery is empty. |
| `jobCategories` | array | no | [] | Keep jobs in these Amazon job categories. Amazon's 37 categories. Leave empty for all categories. |
| `businessCategories` | array | no | [] | Keep jobs in these Amazon business units (AWS, retail, advertising, devices, subsidiaries and more). |
| `teams` | array | no | [] | Keep jobs tagged with these Amazon team labels (optional_search_labels), e.g. aws.team-sde-primary or operations.team-infrastructure. Leave empty for all teams. |
| `scheduleType` | string | no | any | Amazon schedule type. Part-time includes part-time, reduced-time and flex-time variants. |
| `employeeClasses` | array | no | [] | Keep jobs in these employee classes. Regular full-time groups both Amazon spellings. |
| `managerOnly` | boolean | no | false | Only jobs Amazon marks as people-manager roles (is_manager=1). |

13 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "countries": [
    "USA"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "search",
  "locationQuery": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~amazon-jobs-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~amazon-jobs-scraper/runs" \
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
