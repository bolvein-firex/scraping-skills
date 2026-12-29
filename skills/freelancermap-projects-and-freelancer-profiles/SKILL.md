---
name: freelancermap-projects-and-freelancer-profiles
description: "Scrape freelancermap IT projects and freelancer profiles by keyword, category, country, contract and remote filters. Returns skills, budgets, rates, descriptions, history and contact details. Output fields: title, name, headline, company, city and more, as JSON rows. Use it for requests like \"Freelancermap projects\", or a CSV/JSON export of public Freelancermap data."
---

# Freelancermap Projects & Freelancer Profiles

Scrape freelancermap IT projects and freelancer profiles by keyword, category, country, contract and remote filters. Returns skills, budgets, rates, descriptions, history and contact details.

- Actor: https://apify.com/xyrelith-data/freelancermap-it-projects-and-freelancer-finder (ID `xyrelith-data~freelancermap-it-projects-and-freelancer-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/freelancermap-projects-and-freelancer-profiles/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Freelancermap projects
- a repeatable export of public Freelancermap data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `name`: Name
- `headline`: Headline
- `company`: Company
- `city`: City
- `country`: Country
- `contractType`: Contract Type
- `remoteType`: Remote Type
- `rate`: Rate
- `budgetAmount`: Budget Amount

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | projectSearch | What to fetch. |
| `searchQueries` | array | no | [] | One or more keywords, job titles or technologies. Each query is searched separately and its results are merged (mode=projectSearch/freelancerSearch). |
| `startUrls` | array | no | [] | Optional freelancermap search URLs (filters in the URL are copied) or direct project/profile URLs, as {"url": "..."} entries. |
| `category` | string | no |  | Restrict results to one of freelancermap's professional fields (mode=projectSearch/freelancerSearch). |
| `country` | string | no |  | Restrict projects or freelancers to a country (mode=projectSearch/freelancerSearch). |
| `city` | string | no |  | City name, e.g. Berlin, London or Dublin (mode=projectSearch/freelancerSearch). Combine with radiusKm for a wider catchment area. |
| `radiusKm` | integer | no |  | Search radius around the city (mode=projectSearch/freelancerSearch). Only used together with city. |
| `industry` | string | no |  | Restrict projects to a client industry (mode=projectSearch). |
| `remoteType` | string | no |  | On-site, hybrid (any partial remote share) or fully remote projects (mode=projectSearch). |
| `contractType` | string | no |  | Freelance, permanent-position or agency/employee-leasing projects (mode=projectSearch). |
| `sortBy` | string | no | newest | Result ordering. Recently-updated and lowest-rate sorting apply to freelancer profiles; projects fall back to newest (mode=projectSearch/freelancerSearch). |
| `postedWithinDays` | integer | no |  | Only projects published within this many days (mode=projectSearch). |
| `afterProjectId` | integer | no |  | Keep only projects whose freelancermap project ID is greater than this value, for incremental runs (mode=projectSearch). |
| `endClientOnly` | boolean | no | false | Only projects posted directly by the hiring company, excluding agency reposts (mode=projectSearch). |

21 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "python"
  ],
  "includeDetails": false,
  "maxItems": 25,
  "mode": "projectSearch"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~freelancermap-it-projects-and-freelancer-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~freelancermap-it-projects-and-freelancer-finder/runs" \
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
