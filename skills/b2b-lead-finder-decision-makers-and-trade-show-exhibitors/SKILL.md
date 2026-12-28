---
name: b2b-lead-finder-decision-makers-and-trade-show-exhibitors
description: "Build B2B lead lists from public team pages, company registries, SEC filings and trade show exhibitor directories. Filter by title, seniority, industry, size and location, and get verified work emails, booth numbers, websites and social links. Output fields: fullName, jobTitle, seniority, department, companyName and more, as JSON rows. Use it for requests like \"B2B lead\", or a CSV/JSON export of public B2B data."
---

# B2B Lead Finder: Decision Makers & Trade Show Exhibitors

Build B2B lead lists from public team pages, company registries, SEC filings and trade show exhibitor directories. Filter by title, seniority, industry, size and location, and get verified work emails, booth numbers, websites and social links.

- Actor: https://apify.com/dataspryva/b2b-leads-finder (ID `dataspryva~b2b-leads-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/b2b-lead-finder-decision-makers-and-trade-show-exhibitors/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Build your lead list from public team pages](https://www.youtube.com/shorts/-gCEl2Gs6ME)

## When to use

Use this skill when the user wants:

- B2B lead
- a repeatable export of public B2B data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `fullName`: Full Name
- `jobTitle`: Job Title
- `seniority`: Seniority
- `department`: Department
- `companyName`: Company Name
- `companyDomain`: Company Domain
- `eventName`: Event Name
- `booth`: Booth
- `city`: City
- `country`: Country
- `workEmail`: Work Email
- `emailStatus`: Email Status
- `website`: Website
- `profileUrl`: Profile Url
- `source`: Source

All 16 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | companyLeads | Choose how to find leads: decision makers at companies, person/profile/email lookups, URL-parsed searches, or trade-show exhibitor directories. |
| `jobTitles` | array | no |  | (Lead modes) Titles to match, for example CEO, Head of Sales, Software Engineer. Synonyms such as revenue for sales are also matched. |
| `seniorities` | array | no |  | (Lead modes) Normalized seniority levels to keep. |
| `departments` | array | no |  | (Lead modes) Departments or functions to keep. |
| `companyNames` | array | no |  | Company names to resolve and scan for people, or (exhibitorList) company names to keep. |
| `pastCompanies` | array | no |  | (Lead modes) Keep people whose public profile lists one of these past employers. |
| `companyDomains` | array | no |  | Domains to scan in companyLeads/search, or (exhibitorList) only keep exhibitors whose website matches one of these domains. |
| `excludeCompanyDomains` | array | no |  | Drop leads or exhibitors from these website domains. |
| `excludeJobTitles` | array | no |  | Drop leads whose title or headline contains any of these phrases; in exhibitorList, drop matching public contacts from each exhibitor. |
| `industries` | array | no |  | Industry terms for search mode, or (exhibitorList) match exhibitor categories and descriptions. |
| `companySizes` | array | no |  | (Lead modes) Employee-count bands to keep. |
| `countries` | array | no |  | Country names or ISO codes to keep (leads and exhibitors). |
| `regions` | array | no |  | States, provinces or regions to keep (leads and exhibitors). |
| `cities` | array | no |  | Cities to keep (leads and exhibitors). |

27 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "companyDomains": [
    "hubspot.com"
  ],
  "fetchDetails": false,
  "includeContacts": false,
  "maxConcurrency": 4,
  "maxLeads": 2,
  "maxPerCompany": 2,
  "maxPagesPerCompany": 4,
  "dataSources": [
    "website",
    "wikidata",
    "linkedinProfiles"
  ],
  "verifyEmails": false,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~b2b-leads-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~b2b-leads-finder/runs" \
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
