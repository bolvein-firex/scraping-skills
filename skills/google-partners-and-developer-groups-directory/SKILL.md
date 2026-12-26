---
name: google-partners-and-developer-groups-directory
description: "Search Google Ads partner agencies, Google Cloud partners and Google Developer Groups chapters, with certifications, tiers, competencies, addresses and events. Output fields: name, country, website, premier, profileUrl and more, as JSON rows. Use it for requests like \"Google partners\", or a CSV/JSON export of public Google data."
---

# Google Partners & Developer Groups Directory

Search Google Ads partner agencies, Google Cloud partners and Google Developer Groups chapters, with certifications, tiers, competencies, addresses and events.

- Actor: https://apify.com/xyrelith-data/google-partners-directory (ID `xyrelith-data~google-partners-directory`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-partners-and-developer-groups-directory/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google partners
- a repeatable export of public Google data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `country`: Country
- `website`: Website
- `premier`: Premier
- `profileUrl`: Profile Url

All 6 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | adsPartners | Which Google public directory to scrape. Each mode reads its own input block below. |
| `maxItems` | integer | no | 3 | Stop after this many records. The Ads directory paginates in blocks of 100 and the Google Cloud Partner Finder returns at most 30 partners per filter combination. |
| `adsCountry` | string | no | any | Two-letter country code of any agency office. Leave as Any country to scan the whole directory. |
| `adsCertification` | string | no | any | Keep only agencies certified in this Google Ads area. Certifications combine with the other Ads filters (AND). |
| `adsPremierOnly` | boolean | no | false | Keep only Google Premier Partners (the top tier, about 14% of the directory). |
| `adsCompanyName` | string | no |  | Optional name filter, case-insensitive partial match. Example: `Devoteam`. |
| `cloudKeyword` | string | no |  | Free-text search over Google Cloud partner names, taglines and descriptions. Leave empty to list the top partners for the selected filters. |
| `cloudCountry` | string | no | any | Country where the partner has an office. Leave as Any country to use the default global ranking. |
| `cloudCompetency` | string | no | any | Verified Google Cloud competency. Each option includes its level (Competency or Advanced Competency). |
| `cloudIndustry` | string | no | any | Industry competency of the partner. |
| `cloudTier` | string | no | any | Partner tier and program path (Select, Premier or Diamond). |
| `cloudProgram` | string | no | any | Specialized Google Cloud partner program, such as Resellers, Distributors or a Google Cloud Ready program. |
| `gdgRegion` | string | no | any | GDG region. Leave as Any region to include every region. |
| `gdgCountry` | string | no | any | Country of the chapter or of the chapter hosting an event. |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "adsPartners"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 3, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-partners-directory/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-partners-directory/runs" \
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
