---
name: universal-job-indexer-ats-snagajob-reed-and-niche-boards
description: "Collect job postings from 78+ ATS platforms and job boards, plus Snagajob hourly jobs, Reed, RemoteOK and Arbeitnow, CDL trucking, aviation, physician and travel-nursing boards, with pay, location, job type and change tracking. Output fields: source, title, company, platform, locations and more, as JSON rows. Use it for requests like \"Universal job indexer\", or a CSV/JSON export of public Universal data."
---

# Universal Job Indexer: ATS, Snagajob, Reed & Niche Boards

Collect job postings from 78+ ATS platforms and job boards, plus Snagajob hourly jobs, Reed, RemoteOK and Arbeitnow, CDL trucking, aviation, physician and travel-nursing boards, with pay, location, job type and change tracking.

- Actor: https://apify.com/dataspryva/universal-job-indexer (ID `dataspryva~universal-job-indexer`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/universal-job-indexer-ats-snagajob-reed-and-niche-boards/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Universal job indexer
- a repeatable export of public Universal data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `company`: Company
- `jobId`: Job Id
- `platform`: Platform
- `locations`: Locations
- `workplaceType`: Workplace Type
- `employmentType`: Employment Type
- `postedAt`: Posted At
- `status`: Status
- `firstSeenAt`: First Seen At
- `applyUrl`: Apply Url

All 15 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | platforms | How the sources are supplied. The original four ATS modes stay first; source-specific modes pick the matching workflow when `source` is set. |
| `source` | string | no | auto | Which source group to read. `ats` keeps the original 78-platform ATS / job-board index; other values pick an incorporated board or feed. `auto` detects the source from pasted URLs. |
| `platforms` | array | no | [] | Entries like `greenhouse:stripe`, `lever:spotify`, `ashby:ramp`, `workday:salesforce/External_Career_Site`, `niceboard:unitedwayjobbank`, or `wp-job-manager:https://example.com`. |
| `urls` | array | no | [] | Paste any public careers page, ATS board URL or individual job URL. The platform is auto-detected. |
| `companies` | array | no | [] | Company names or website domains. The actor looks for the careers page and ATS, then falls back to known ATS board patterns. |
| `jobBoardUrls` | array | no | [] | Public job-board URLs. Niceboard and WP Job Manager get native feeds; other boards are read through JobPosting JSON-LD or embedded JSON. |
| `jobIds` | array | no | [] | Job IDs or result URLs for byId / jobDetails modes (PracticeLink, Vivian Health, expanded feeds). URLs and bare IDs are both accepted. |
| `slugs` | array | no | [] | Used with `platform` in bySlugs mode: Personio/BambooHR/Rippling/Jobvite slug, ADP cid or `cid\|ccId\|lang`, Paylocity company GUID, or UKG `tenant/board-id`. Board URLs also work. |
| `platform` | string | no | personio | The HR/payroll platform used for every entry in `slugs` (mode=bySlugs). |
| `indexName` | string | no | default | Persistent index name. Reuse it on scheduled runs to keep firstSeenAt / changed / closed history in the named key-value store and dataset. |
| `indexView` | string | no | all | All current open jobs, only jobs new in this run, only changed jobs, or only jobs closed in this run. |
| `keyword` | string | no |  | Case-insensitive text match in the title, or in the title and description. |
| `matchTitleOnly` | boolean | no | false | When enabled, the keyword is not searched in descriptions. |
| `companyFilter` | string | no |  | Keep jobs whose company name or company domain contains this text. |

42 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "source": "ats",
  "platforms": [
    "greenhouse:airbnb"
  ],
  "includeDetails": false,
  "discipline": "nursing",
  "maxJobsPerSource": 1,
  "maxItems": 25,
  "mode": "platforms",
  "location": "New York, NY",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~universal-job-indexer/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~universal-job-indexer/runs" \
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
