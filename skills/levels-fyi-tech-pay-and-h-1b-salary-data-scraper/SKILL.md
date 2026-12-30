---
name: levels-fyi-tech-pay-and-h-1b-salary-data-scraper
description: "Pull Levels.fyi pay by company, role and level with base, stock, bonus and total compensation, plus H-1B LCA filings with wages, prevailing wages, worksites and job titles by employer for tech salary benchmarking. Output fields: source, company, jobFamily, level, baseSalary and more, as JSON rows. Use it for requests like \"Levels.fyi tech pay scraper\", or a CSV/JSON export of public Levels.fyi data."
---

# Levels.fyi Tech Pay & H-1B Salary Data Scraper

Pull Levels.fyi pay by company, role and level with base, stock, bonus and total compensation, plus H-1B LCA filings with wages, prevailing wages, worksites and job titles by employer for tech salary benchmarking.

- Actor: https://apify.com/crawlyth-forge/levels-fyi-pay-leveling-and-leaderboard-scraper (ID `crawlyth-forge~levels-fyi-pay-leveling-and-leaderboard-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/levels-fyi-tech-pay-and-h-1b-salary-data-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Levels.fyi tech pay scraper
- a repeatable export of public Levels.fyi data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `company`: Company
- `jobFamily`: Job Family
- `level`: Level
- `jobTitle`: Job Title
- `baseSalary`: Base Salary
- `totalCompensation`: Total Compensation
- `medianTotalCompensation`: Median Total Compensation
- `worksiteCity`: Worksite City
- `worksiteState`: Worksite State
- `filingYear`: Filing Year
- `url`: Url

All 23 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | byCompanyByRole | What to scrape. Levels.fyi modes cover company/role compensation, leaderboards, search and URL routing; the h1b* modes use the Levels.fyi H-1B salary database… |
| `source` | string | no | auto | Which data source to use. `auto` routes from the chosen mode and legacy inputs: Levels.fyi compensation by default, DOL LCA for `search`/`byCaseNumbers` with LCA fields, and the… |
| `company` | string | no | google | Levels.fyi company slug or name (modes=byCompany / byCompanyByRole / byCompanyByRoleLevel). For H-1B and USCIS employer searches use `employerName`. |
| `role` | string | no | software-engineer | Job-family slug (modes=byCompanyByRole / byCompanyByRoleLevel / byRole / byRoleLocation). All 176 live Levels.fyi job-family slugs are listed. |
| `h1bYear` | string | no | latest | Which Levels.fyi H-1B filing year to scan (modes=h1bSalarySearch with source=levelsH1b). `latest` is the newest published year; `all` scans across all years (first 500 pages). |
| `fiscalYear` | string | no | latest | Which DOL LCA disclosure file to scan (source=dolLca). `latest` auto-discovers the newest quarterly file; older years are closed/final cumulative Q4 files. |
| `uscisFiscalYear` | string | no | latest | Which USCIS H-1B Employer Data Hub file to scan (source=uscisH1b). The public archive covers FY2009-FY2023; `latest` is the newest archived year (FY2023). |
| `caseNumbers` | array | no | [] | Exact LCA case numbers to look up, e.g. `I-200-25181-143022`. |
| `employerName` | string | no |  | Case-insensitive substring match on employer legal name or trade name/DBA for DOL LCA, employer name for Levels.fyi H-1B and USCIS, and employment ranking filters. |
| `jobTitle` | string | no |  | Case-insensitive substring match on the job title (DOL LCA, Levels.fyi H-1B, BLS OEWS). For a full SOC occupation-title filter use `socTitle`. |
| `socCode` | string | no |  | Exact match or prefix match against the Standard Occupational Classification code, e.g. `19-2031` or `19-2031.00`. |
| `caseStatus` | string | no |  | Filter to a specific case status. |
| `visaClass` | string | no |  | Filter to a specific visa classification. |
| `worksiteState` | string | no |  | US state/territory filter (two-letter code). Applies to DOL LCA worksite state, Levels.fyi H-1B worksite state, and BLS OEWS state area (required when `blsAreaLevel=state`). |

45 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "includeSamples": false,
  "includeRedactedSamples": false,
  "maxItems": 10,
  "mode": "byCompanyByRole",
  "search": "New York, NY",
  "maxTotalCompensation": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxTotalCompensation` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~levels-fyi-pay-leveling-and-leaderboard-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~levels-fyi-pay-leveling-and-leaderboard-scraper/runs" \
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
