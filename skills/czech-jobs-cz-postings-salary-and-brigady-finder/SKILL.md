---
name: czech-jobs-cz-postings-salary-and-brigady-finder
description: "Search Jobs.cz postings and brigady gigs by keyword, city or profession. Get salary (including hidden ranges), full descriptions, benefits, education, languages, contract, remote type, dates, logo, Atmoskop and contact details. Output fields: title, company, location, salaryText, employmentTypes and more, as JSON rows. Use it for requests like \"Czech Jobs.cz postings, salary\", or a CSV/JSON export of public Czech data."
---

# Czech Jobs.cz Postings, Salary & Brigady Finder

Search Jobs.cz postings and brigady gigs by keyword, city or profession. Get salary (including hidden ranges), full descriptions, benefits, education, languages, contract, remote type, dates, logo, Atmoskop and contact details.

- Actor: https://apify.com/xyrelith-data/czech-jobs-cz-postings-salary-and-brigady-finder (ID `xyrelith-data~czech-jobs-cz-postings-salary-and-brigady-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/czech-jobs-cz-postings-salary-and-brigady-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Czech Jobs.cz postings, salary
- a repeatable export of public Czech data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `company`: Company
- `location`: Location
- `salaryText`: Salary Text
- `employmentTypes`: Employment Types
- `postedDate`: Posted Date
- `url`: Url

All 14 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch. Search by keyword, browse a city/region, browse a profession, browse the separate part-time brigady board, or scrape specific jobs.cz search and job URLs. |
| `searchQueries` | array | no | [] | One or more free-text keywords, e.g. `python`, `účetní`, `řidič`. Each query is paginated and results are de-duplicated. |
| `startUrls` | array | no | [] | jobs.cz search pages, job detail pages, brigady pages, or employer-branded job URLs. Job URLs return full detail when the page publishes it; employer pages return title, company… |
| `location` | string | no |  | Curated city/region. Required for mode=byLocation; narrows keyword and category searches; limits brigady to a 10-50 km radius. Pick `(none)` for no restriction. |
| `locationSlugCustom` | string | no |  | jobs.cz URL slug for a city not in the dropdown, e.g. `vsetin` or `havirov`. Overrides `location`. Use lowercase, no diacritics, hyphens for spaces. Not supported in mode=brigady. |
| `category` | string | no |  | Curated profession/category. Required for mode=byCategory; narrows a city browse. Pick `(none)` for no restriction. Not applied in mode=brigady. |
| `categorySlugCustom` | string | no |  | jobs.cz URL slug for a profession not in the dropdown, e.g. `architekt` or `ucitel`. Overrides `category`. Use the slug exactly as jobs.cz shows it. Not applied in mode=brigady. |
| `salaryMinCzk` | integer | no | 0 | Only return main-board jobs at or above this gross monthly salary in Czech crowns. jobs.cz filters on each ad's internal salary data, so non-disclosing ads are not excluded and… |
| `hourlyRateMin` | string | no | any | Only return brigady gigs at or above this hourly rate. jobs.cz offers exactly these five fixed thresholds. Ignored in every other mode; use `salaryMinCzk` there. |
| `radiusKm` | string | no |  | Widen or narrow the distance match around a location. Has no effect without a location. The current jobs.cz search app ignores radius, so these runs use the legacy jobs.cz pages. |
| `datePosted` | string | no | any | Restrict results to jobs posted or updated within this window. Works in every mode, including brigady. |
| `employmentTypes` | array | no | [] | Full-time, part-time, internship/trainee or temporary work. Leave empty for any. Ignored in mode=brigady. |
| `contractTypes` | array | no | [] | Type of legal working relationship. Leave empty for any. Ignored in mode=brigady. |
| `education` | string | no | any | Required education level. Ignored in mode=brigady. |

6 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQueries": [
    "python"
  ],
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~czech-jobs-cz-postings-salary-and-brigady-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~czech-jobs-cz-postings-salary-and-brigady-finder/runs" \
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
