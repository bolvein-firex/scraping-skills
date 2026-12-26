---
name: cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text
description: "Search Spain's official CENDOJ case-law database by text, ROJ, ECLI, court, jurisdiction, date and more. Get structured ruling metadata, official document and PDF links, and optional full judgment text with cited legislation. Output fields: roj, ecli, court, resolutionDate, documentUrl and more, as JSON rows. Use it for requests like \"CENDOJ jurisprudence\", or a CSV/JSON export of public CENDOJ data."
---

# CENDOJ Jurisprudence Finder: Spanish Court Rulings & Full Text

Search Spain's official CENDOJ case-law database by text, ROJ, ECLI, court, jurisdiction, date and more. Get structured ruling metadata, official document and PDF links, and optional full judgment text with cited legislation.

- Actor: https://apify.com/xyrelith-data/cendoj-jurisprudence-finder (ID `xyrelith-data~cendoj-jurisprudence-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/cendoj-jurisprudence-finder-spanish-court-rulings-and-full-text/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- CENDOJ jurisprudence
- a repeatable export of public CENDOJ data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `roj`: Roj
- `ecli`: Ecli
- `court`: Court
- `resolutionDate`: Resolution Date
- `resolutionType`: Resolution Type
- `documentUrl`: Document Url

All 9 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | search | `search` runs a CENDOJ search with any combination of query and filters. `byIdentifiers` looks up exact ROJ, ECLI, resolution numbers or pasted CENDOJ document URLs. |
| `searchQuery` | string | no |  | Free-text search (mode=search). CENDOJ syntax works: `Y` (AND), `O` (OR), `NO` (NOT), "exact phrase", and `*` wildcards (max 8). Leave empty to search by filters only. |
| `identifiers` | array | no | [] | Exact identifiers to look up (mode=byIdentifiers). Accepts ROJ (e.g. `STS 3877/2014`), ECLI (e.g. `ECLI:ES:TS:2014:3877`), a resolution number (e.g. |
| `maxItems` | integer | no | 50 | Maximum number of rulings to save. CENDOJ returns at most 200 per query; when you ask for more, the actor automatically splits date ranges and deduplicates the results. |
| `sort` | string | no | Newest first | Result order. Newest/Oldest first support collecting more than 200 results by splitting date ranges; the other orders are capped by CENDOJ at 200. |
| `jurisdictions` | array | no | [] | Keep only rulings from these jurisdictions. Leave empty for all. |
| `courtTypes` | array | no | [] | Keep only these courts and chambers. Leave empty for all. |
| `resolutionTypes` | array | no | [] | Keep only these broad decision types: Auto (interlocutory order), Sentencia (judgment) or Acuerdo (agreement). |
| `resolutionSubtypes` | array | no | [] | Narrow by specific decision subtype. Leave empty for all. |
| `section` | string | no |  | Section number as used by the court (e.g. `5`). Leave empty for all sections. |
| `sectionAuto` | string | no | any | Destination section for admission orders of cassation appeals. |
| `plenaryOnly` | boolean | no | false | Only rulings decided by the full court (Pleno) of the Tribunal Supremo or Audiencia Nacional. |
| `autonomousCommunities` | array | no | [] | Keep only rulings from courts in these autonomous communities. Leave empty for all. |
| `provinces` | array | no | [] | Keep only rulings from courts in these provinces. Leave empty for all. |

13 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchQuery": "despido improcedente",
  "maxItems": 25,
  "mode": "search"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~cendoj-jurisprudence-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~cendoj-jurisprudence-finder/runs" \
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
