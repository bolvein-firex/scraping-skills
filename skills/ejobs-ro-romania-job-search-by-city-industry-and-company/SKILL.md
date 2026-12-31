---
name: ejobs-ro-romania-job-search-by-city-industry-and-company
description: "Search eJobs.ro job listings by keyword, city/county, industry/department, or every open role at one employer, with contract type, career level, salary and posting dates per job. Output fields: title, companyName, location, contractTypes, postedDate and more, as JSON rows. Use it for requests like \"eJobs.ro romania job search\", or a CSV/JSON export of public eJobs.ro data."
---

# eJobs.ro Romania Job Search by City, Industry & Company

Search eJobs.ro job listings by keyword, city/county, industry/department, or every open role at one employer, with contract type, career level, salary and posting dates per job.

- Actor: https://apify.com/crawlyth-forge/ejobs-ro-romania-job-search-by-city-industry (ID `crawlyth-forge~ejobs-ro-romania-job-search-by-city-industry`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/ejobs-ro-romania-job-search-by-city-industry-and-company/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- eJobs.ro romania job search
- a repeatable export of public eJobs.ro data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `companyName`: Company Name
- `location`: Location
- `contractTypes`: Contract Types
- `postedDate`: Posted Date
- `url`: Url

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | What to fetch: free-text keyword search, browse by city/county, browse by industry/department, list a specific company's open jobs, or look up one or more jobs directly by URL. |
| `searchQuery` | string | no |  | Free-text keyword to search job titles for, e.g. `python`, `contabil`, `inginer constructii` (mode=search, required; optional refine in modes byLocation/byCategory; not used in… |
| `companyId` | integer | no |  | eJobs.ro's internal numeric company id (mode=byCompany, required). Every job record this actor returns already includes `companyId` and `companyUrl` — copy the id from a prior… |
| `companySlug` | string | no |  | Cosmetic URL slug from `companyUrl`, e.g. `profi-rom-food-srl` (mode=byCompany, optional). eJobs.ro resolves the company purely from `companyId`, so this can be left blank — any… |
| `jobUrls` | array | no | [] | One or more direct eJobs.ro job-detail URLs to look up, e.g. `https://www.ejobs.ro/user/locuri-de-munca//` — the same URL format this actor's own `url` output field returns… |
| `location` | string | no |  | Browse jobs in a specific major city, remotely, or abroad (mode=byLocation, required unless `county` is set; optional refine in other modes; not used in modes byCompany/byUrl). |
| `county` | string | no |  | Browse jobs across an entire Romanian county (mode=byLocation, required unless `location` is set; optional refine in other modes; not used in modes byCompany/byUrl). |
| `industry` | string | no |  | Browse jobs by employer industry (mode=byCategory, required unless `department` is set; optional refine in other modes; not used in modes byCompany/byUrl). |
| `department` | string | no |  | Browse jobs by job function / department (mode=byCategory, required unless `industry` is set; optional refine in other modes; not used in modes byCompany/byUrl). |
| `contractType` | string | no |  | Filter by employment contract type (modes search/byLocation/byCategory, optional; not used in modes byCompany/byUrl). |
| `careerLevel` | string | no |  | Filter by required seniority / experience level (modes search/byLocation/byCategory, optional; not used in modes byCompany/byUrl). |
| `educationLevel` | string | no |  | Filter by required education level (modes search/byLocation/byCategory, optional; not used in modes byCompany/byUrl). |
| `salaryDisclosedOnly` | boolean | no | false | Only return listings where the employer published a salary or salary range (eJobs.ro's own "Salarii" filter). |
| `sortBy` | string | no | relevance | Result order: relevance (eJobs.ro's default ranking) or newest first. Not used in mode=byCompany. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "manager",
  "companyId": 314533,
  "companySlug": "profi-rom-food-srl",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~ejobs-ro-romania-job-search-by-city-industry/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~ejobs-ro-romania-job-search-by-city-industry/runs" \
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
