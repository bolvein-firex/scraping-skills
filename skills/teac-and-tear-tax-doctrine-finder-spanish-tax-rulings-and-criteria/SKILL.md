---
name: teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criter
description: "Search Spain's TEAC and TEAR economic-administrative tax doctrine in DYCTEA and the 1998-2013 historical TEAC archive. Get binding doctrine, criterion text, resolution metadata, cited norms, concept tags and optional full resolution text. Output fields: source, tribunal, resolutionDate, calificacion, subject and more, as JSON rows. Use it for requests like \"TEAC & TEAR tax doctrine\", or a CSV/JSON export of public TEAC data."
---

# TEAC & TEAR Tax Doctrine Finder: Spanish Tax Rulings & Criteria

Search Spain's TEAC and TEAR economic-administrative tax doctrine in DYCTEA and the 1998-2013 historical TEAC archive. Get binding doctrine, criterion text, resolution metadata, cited norms, concept tags and optional full resolution text.

- Actor: https://apify.com/xyrelith-data/teac-dyctea-doctrine-finder (ID `xyrelith-data~teac-dyctea-doctrine-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/teac-and-tear-tax-doctrine-finder-spanish-tax-rulings-and-criteria/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find the tax criteria behind your VAT review](https://www.youtube.com/shorts/Uyvf6JOH3mI)

## When to use

Use this skill when the user wants:

- TEAC & TEAR tax doctrine
- a repeatable export of public TEAC data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `criterionId`: Criterion Id
- `tribunal`: Tribunal
- `resolutionDate`: Resolution Date
- `calificacion`: Calificacion
- `subject`: Subject
- `documentUrl`: Document Url

All 11 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | search | `search` runs a free-text and filtered search. `byNumber` looks up exact resolution numbers or criterion URLs/IDs. `byTribunal` browses one or more DYCTEA tribunals. |
| `source` | string | no |  | Which database(s) to search. Leave empty to use the mode default: DYCTEA for search/byTribunal/byTaxConcept/doctrine, both databases for byNumber, and historical for historical. |
| `searchText` | string | no |  | Free text. In DYCTEA every word must appear; in the historical archive the phrase is matched as published. Leave empty to browse with filters. |
| `exactPhrase` | string | no |  | Optional phrase that must appear verbatim in DYCTEA; in the historical archive it is an additional required phrase. Combine with Search text if needed. |
| `searchIn` | string | no | criterios | Where the free text is matched: the criterion text, the full resolution text, or both. |
| `criteriaType` | string | no | all | Binding doctrine (`Doctrina`) is the TEAC doctrine that binds the tax administration. `All criteria` includes non-binding TEAR criteria. |
| `tribunals` | array | no | [] | Keep only these DYCTEA resolving units. Leave empty for all. The historical archive only contains the central TEAC; use Historical vocalía there. |
| `taxConcept` | string | no |  | Browse criteria tagged with a main Spanish tax. In DYCTEA it uses the site's own concept taxonomy; in the historical archive it maps to the corresponding level-1 area where one… |
| `concepts` | array | no | [] | DYCTEA-only concept tags such as `Exenciones`, `Operaciones vinculadas` or `Prescripción`. The site accepts at most three concept filters in total, counting Tax concept. |
| `norm` | string | no |  | DYCTEA-only filter by the norm cited in the criterion. Pass a law title (e.g. `Ley 58/2003 General Tributaria`) or the site code (e.g. `01:01:00:00:00`). |
| `precepto` | string | no |  | DYCTEA-only article/provision within Cited norm, e.g. `221` or `34.1`. Requires norm. |
| `dateFrom` | string | no |  | Earliest resolution date. Use YYYY-MM-DD or DD/MM/YYYY. |
| `dateTo` | string | no |  | Latest resolution date. Use YYYY-MM-DD or DD/MM/YYYY. |
| `identifiers` | array | no | [] | Exact lookups for mode=byNumber. Accepts DYCTEA resolution numbers (00/60616/2026/00/00), historical numbers (00/5595/2011), criterion IDs (00/60616/2026/00/0/1), number/year… |

10 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "searchText": "operaciones vinculadas",
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~teac-dyctea-doctrine-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~teac-dyctea-doctrine-finder/runs" \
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
