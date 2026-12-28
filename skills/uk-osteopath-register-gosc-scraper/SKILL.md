---
name: uk-osteopath-register-gosc-scraper
description: "Search the General Osteopathic Council's official UK osteopath register by exact surname, town, postcode or registration number. Get practising status, regulatory notices, qualifications, every practice contact and optional distance. Output fields: name, registrationNumber, practisingStatus, statusCategory, isPractising and more, as JSON rows. Use it for requests like \"UK osteopath register scraper\", or a CSV/JSON export of public UK data."
---

# UK Osteopath Register (GOsC) Scraper

Search the General Osteopathic Council's official UK osteopath register by exact surname, town, postcode or registration number. Get practising status, regulatory notices, qualifications, every practice contact and optional distance.

- Actor: https://apify.com/vexaloom-labs/general-osteopathic-council-register-scraper (ID `vexaloom-labs~general-osteopathic-council-register-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/uk-osteopath-register-gosc-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- UK osteopath register scraper
- a repeatable export of public UK data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `registrationNumber`: Registration Number
- `practisingStatus`: Practising Status
- `statusCategory`: Status Category
- `isPractising`: Is Practising
- `primaryPracticeName`: Primary Practice Name
- `distanceMiles`: Distance Miles

All 8 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | Choose how to query the register. |
| `surname` | string | no |  | Exact surname as held by the register, case-insensitive (for example Smith). Partial surnames such as Smit do not match. |
| `location` | string | no |  | Exact town, county or country name, or a UK postcode/outcode such as SW1A 1AA or SW1A. Town names must match the register's own location labels. |
| `radius` | string | no | 10mi | Radius used when location is a UK postcode or outcode. Town and county searches use the register's own boundary. |
| `firstName` | string | no |  | Optional case-insensitive contains filter applied to the first-name part of the register name. |
| `disabilityAccess` | boolean | no | false | Only return osteopaths whose practice reports disabled access. Partial access counts as access, matching the register's own filter. |
| `homeVisit` | boolean | no | false | Only return osteopaths whose practice reports home visits. |
| `welshSpoken` | boolean | no | false | Only return osteopaths whose practice reports that Welsh is spoken. |
| `status` | string | no |  | Optional exact status filter applied after each register entry is read. Leave blank for every status. |
| `registeredAfter` | string | no |  | Optional ISO date (YYYY-MM-DD). Only return entries whose date of registration is on or after this date. |
| `registeredBefore` | string | no |  | Optional ISO date (YYYY-MM-DD). Only return entries whose date of registration is on or before this date. |
| `qualificationContains` | string | no |  | Optional case-insensitive text filter over the published qualifications, for example Ost or DO. |
| `registrationNumbers` | array | no |  | Exact registration numbers for byRegistrationNumbers mode. Strings or integers are accepted; duplicates and leading zeros are normalised. |
| `maxItems` | integer | no | 50 | Hard cap on emitted osteopath records. The full practice-linked register currently holds about 5,688 unique registrants. |

Example (`references/example-input.json`):

```json
{
  "surname": "Smith",
  "registrationNumbers": [
    "1766"
  ],
  "maxItems": 25,
  "mode": "search",
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~general-osteopathic-council-register-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~general-osteopathic-council-register-scraper/runs" \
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
