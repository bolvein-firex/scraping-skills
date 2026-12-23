---
name: gitlab-careers-job-listings-and-company-profile-extractor
description: "Get every live GitLab job opening with salary ranges, department paths, divisions, offices, remote status, publish/update dates, and full descriptions, plus future-opportunity forms and a rich GitLab careers company profile. Output fields: title, companyName, salaryMin, salaryMax, salaryCurrency and more, as JSON rows. Use it for requests like \"GitLab careers job listings scraper\", or a CSV/JSON export of public GitLab data."
---

# GitLab Careers Job Listings & Company Profile Extractor

Get every live GitLab job opening with salary ranges, department paths, divisions, offices, remote status, publish/update dates, and full descriptions, plus future-opportunity forms and a rich GitLab careers company profile.

- Actor: https://apify.com/dataspryva/gitlab-careers-job-listings-and-company-profile (ID `dataspryva~gitlab-careers-job-listings-and-company-profile`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/gitlab-careers-job-listings-and-company-profile-extractor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Put GitLab salary data in one sheet](https://www.youtube.com/shorts/quwZz-RlL0I)

## When to use

Use this skill when the user wants:

- GitLab careers job listings scraper
- a repeatable export of public GitLab data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `companyName`: Company Name
- `location`: Location
- `workplaceType`: Workplace Type
- `division`: Division
- `departmentNames`: Department Names
- `salaryMin`: Salary Min
- `salaryMax`: Salary Max
- `salaryCurrency`: Salary Currency
- `url`: Url

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | searchJobs | Choose how to collect GitLab data: search open roles, list all open roles, filter by department, resolve exact job IDs or URLs, list future-opportunity forms, or read the GitLab… |
| `searchQuery` | string | no |  | Keyword used by searchJobs mode. Matches the job title, company, location, requisition ID, department, and division (case-insensitive). |
| `department` | string | no |  | Keep jobs in this GitLab department or anywhere below it in the department tree. Required for byDepartment mode. |
| `division` | string | no |  | Keep jobs in one top-level GitLab division. |
| `office` | string | no |  | Keep jobs attached to this GitLab office or region. |
| `quotaCoverageType` | string | no |  | Keep sales roles with this quota-coverage classification. Jobs without a quota classification are excluded when this filter is set. |
| `includeFutureOpportunities` | boolean | no | false | Also include GitLab's expression-of-interest forms for future roles when listing open jobs. |
| `jobIds` | array | no |  | Exact Greenhouse job IDs for byJobIds mode. Both GitLab boards are checked. |
| `jobUrls` | array | no |  | Exact Greenhouse job URLs for byJobUrls mode. Accepts job-boards.greenhouse.io and boards.greenhouse.io links for the gitlab and gitlabcrm boards. |
| `locationContains` | string | no |  | Optional case-insensitive location substring filter, for example Italy, Remote, EMEA, or United States. |
| `remoteOnly` | boolean | no | false | Keep only postings whose location is listed as remote. |
| `publishedFrom` | string | no |  | Optional ISO date/time lower bound for firstPublishedAt. |
| `updatedFrom` | string | no |  | Optional ISO date/time lower bound for updatedAt. |
| `sortBy` | string | no | firstPublishedDesc | Sort order for job list modes. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "engineer"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 5, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~gitlab-careers-job-listings-and-company-profile/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~gitlab-careers-job-listings-and-company-profile/runs" \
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
