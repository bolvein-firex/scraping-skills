---
name: clinical-trial-registry-search-us-eu-who-isrctn-and-eudract
description: "Search clinical trials across ClinicalTrials.gov, the EU CTIS register, the WHO ICTRP portal, ISRCTN and the EU Clinical Trials Register (EudraCT). Get eligibility, status, phase, sponsors, sites, conditions, interventions, outcomes and results. Output fields: source, briefTitle, overallStatus, phases, conditions and more, as JSON rows. Use it for requests like \"Clinical trial registry search\", or a CSV/JSON export of public Clinical data."
---

# Clinical Trial Registry Search: US, EU, WHO, ISRCTN & EudraCT

Search clinical trials across ClinicalTrials.gov, the EU CTIS register, the WHO ICTRP portal, ISRCTN and the EU Clinical Trials Register (EudraCT). Get eligibility, status, phase, sponsors, sites, conditions, interventions, outcomes and results.

- Actor: https://apify.com/crawlyth-forge/clinicaltrials-gov-trial-registry-and-eligibility (ID `crawlyth-forge~clinicaltrials-gov-trial-registry-and-eligibility`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/clinical-trial-registry-search-us-eu-who-isrctn-and-eudract/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Clinical trial registry search
- a repeatable export of public Clinical data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `nctId`: Nct Id
- `briefTitle`: Brief Title
- `overallStatus`: Overall Status
- `studyType`: Study Type
- `phases`: Phases
- `conditions`: Conditions
- `leadSponsor`: Lead Sponsor
- `enrollmentCount`: Enrollment Count
- `startDate`: Start Date
- `completionDate`: Completion Date
- `hasResults`: Has Results
- `studyUrl`: Study Url

All 29 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Lookup axis or mode. Search/browse modes work across registries (source-specific query fields apply); byNctIds is ClinicalTrials.gov exact lookup, byTrialId/byTrialIds look up… |
| `source` | string | no |  | Which clinical-trial registry to query. `auto` (the default when omitted) reads the host of `startUrl`, legacy source keys or trial ID shape; with no hint it uses… |
| `searchQuery` | string | no |  | Free-text query sent to the selected registry (ClinicalTrials.gov full-record search, EU CTIS title, WHO ICTRP condition/title, ISRCTN full-record query, EU CTR protocol query). |
| `conditionQuery` | string | no |  | Disease, condition or medical term across registries (e.g. `diabetes`, `breast cancer`, `Alzheimer disease`). |
| `interventionQuery` | string | no |  | Drug name, device, biological or therapy across registries (e.g. `metformin`, `pembrolizumab`, `CAR-T`). |
| `interventionTypes` | array | no | [] | ClinicalTrials.gov: keep studies with any of the selected intervention types. Empty = no filter. |
| `locationQuery` | string | no |  | ClinicalTrials.gov: geographic location text (`Boston`, `California`, `United States`). On other registries it is used as a country/location hint when `country` and `countryText`… |
| `sponsorQuery` | string | no |  | Lead sponsor or collaborator name. ClinicalTrials.gov uses `sponsorScope` to choose lead-only or lead+collaborator; other registries match sponsor organisation names. |
| `sponsorScope` | string | no |  | ClinicalTrials.gov only: match `sponsorQuery` against the lead sponsor only or against lead sponsor plus collaborators. |
| `titleQuery` | string | no |  | Words from the brief/public title, official/scientific title or acronym. |
| `outcomeQuery` | string | no |  | Words from a primary or secondary outcome measure (ClinicalTrials.gov and ISRCTN). |
| `studyIdQuery` | string | no |  | The sponsor's own study identifier on ClinicalTrials.gov (e.g. `20-0006`, `SC2900`). Exact identifier only. |
| `facilityQuery` | string | no |  | Trial-site facility name on ClinicalTrials.gov (e.g. `Mayo Clinic`, `Johns Hopkins`). |
| `secondaryId` | string | no |  | Supplementary identifier such as a sponsor protocol or IND/IDE number, matched against WHO ICTRP records. |

55 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "source": "auto",
  "searchQuery": "cancer immunotherapy",
  "sponsorScope": "lead",
  "ageRangeUnit": "years",
  "sort": "relevance",
  "maxItems": 25,
  "mode": "search",
  "locationQuery": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~clinicaltrials-gov-trial-registry-and-eligibility/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~clinicaltrials-gov-trial-registry-and-eligibility/runs" \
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
