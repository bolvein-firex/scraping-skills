---
name: seek-com-au-job-search-with-salary-and-work-type-filters
description: "Search SEEK Australia and New Zealand by keyword, location, work type, salary, date or classification, or paste search/company/job URLs. Returns full descriptions, parsed salary, contacts, company profiles and applicant counts from SEEK's JSON API. Output fields: shareLink, title, companyLogo, salary, salaryDetails and more, as JSON rows. Use it for requests like \"Seek.com.au job search\", or a CSV/JSON export of public Seek.com.au data."
---

# Seek.com.au Job Search with Salary & Work-Type Filters

Search SEEK Australia and New Zealand by keyword, location, work type, salary, date or classification, or paste search/company/job URLs. Returns full descriptions, parsed salary, contacts, company profiles and applicant counts from SEEK's JSON API.

- Actor: https://apify.com/nimbryxo-studio/seek-com-au-job-search-with-salary-and-work-type (ID `nimbryxo-studio~seek-com-au-job-search-with-salary-and-work-type`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/seek-com-au-job-search-with-salary-and-work-type-filters/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Your salary sheet starts with public job ads](https://www.youtube.com/shorts/RnAktOn7kOE)

## When to use

Use this skill when the user wants:

- Seek.com.au job search
- a repeatable export of public Seek.com.au data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's README (Output section):

- `id`: Id
- `shareLink`: Share Link
- `title`: Title
- `companyLogo`: Company Logo
- `location`: Location
- `workTypeLabels`: Work Type Labels
- `salary`: Salary
- `salaryDetails`: Salary Details
- `classifications`: Classifications
- `contactMatches`: Contact Matches
- `branding`: Branding
- `companyProfile`: Company Profile
- `tags`: Tags
- `market`: Market
- `detailFetched`: Detail Fetched

All 17 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `searchUrls` | array | no | [] | Paste SEEK search URLs, category pages, company pages or direct job links. AU and NZ links can be mixed. Leave empty to search by keywords/filters below. |
| `searchTerms` | array | no | [] | One search per keyword phrase, e.g. "python developer", "registered nurse". Results from all phrases are merged and de-duplicated. |
| `location` | string | no |  | City, suburb or region, e.g. "Sydney", "Geelong", "Auckland". Use with the state and radius below to narrow a keyword search. |
| `state` | string | no |  | Australian state or territory. State abbreviations from old tasks are mapped automatically. For VIC and WA, SEEK resolves a state-only search to Melbourne/Perth; add a regional… |
| `postCode` | string | no |  | Australian 4-digit postcode. Used as the search location when no city is supplied. |
| `radius` | integer | no |  | Radius around the location or postcode. Requires Location or Postcode to have an effect. |
| `country` | string | no | AU | Australia (seek.com.au) or New Zealand (seek.co.nz). NZ keyword searches use SEEK's New Zealand market automatically. |
| `workTypes` | array | no | [] | Keep only these employment types. Applied on SEEK's side, so pages fill with matching jobs. |
| `workArrangements` | array | no | [] | Keep only on-site, hybrid or remote jobs. |
| `dateRange` | string | no | any | Only jobs posted within this window. SEEK's own date filter, re-checked per record. |
| `salaryType` | string | no | any | Annual or hourly. Old values (AnnualPackage, YearlyPackage, HourlyRate, MonthlyPackage) are mapped automatically. When set, jobs without a parsed salary of that basis are skipped. |
| `salaryMin` | integer | no |  | Minimum salary in the market's currency. SEEK's salary filter plus a local check on the parsed salary label. |
| `salaryMax` | integer | no |  | Maximum salary in the market's currency. SEEK's salary filter plus a local check on the parsed salary label. |
| `classification` | string | no |  | SEEK's top-level job family. Leave empty for all families. |

12 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchUrls": [
    "https://au.seek.com/software-engineer-jobs/in-All-Melbourne-VIC"
  ],
  "maxItems": 25,
  "scrapeJobDetails": false,
  "maxConcurrency": 2,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~seek-com-au-job-search-with-salary-and-work-type/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~seek-com-au-job-search-with-salary-and-work-type/runs" \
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
