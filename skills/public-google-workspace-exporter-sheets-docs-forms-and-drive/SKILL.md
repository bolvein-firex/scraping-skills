---
name: public-google-workspace-exporter-sheets-docs-forms-and-drive
description: "Export public Google Sheets, Docs, Slides, Forms, Drive folders and Calendars without connecting a Google account. Reads typed sheet rows, document text and Markdown, slide notes, form questions, recursive folder metadata and calendar events from links shared with anyone. Output fields: title, name, sheetTitle, rowNumber, questionText and more, as JSON rows. Use it for requests like \"Public google workspace exporter\", or a CSV/JSON export of public Public data."
---

# Public Google Workspace Exporter: Sheets, Docs, Forms & Drive

Export public Google Sheets, Docs, Slides, Forms, Drive folders and Calendars without connecting a Google account. Reads typed sheet rows, document text and Markdown, slide notes, form questions, recursive folder metadata and calendar events from links shared with anyone.

- Actor: https://apify.com/xyrelith-data/google-workspace-public-exporter (ID `xyrelith-data~google-workspace-public-exporter`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/public-google-workspace-exporter-sheets-docs-forms-and-drive/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Public google workspace exporter
- a repeatable export of public Public data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `title`: Title
- `name`: Name
- `sheetTitle`: Sheet Title
- `rowNumber`: Row Number
- `questionText`: Question Text
- `start`: Start
- `folderPathString`: Folder Path String
- `errorType`: Error Type

All 9 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `startUrls` | array | yes | ["`https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms/edit"]` | Links shared with 'Anyone with the link'. Sheets, Docs, Slides, Forms, Drive folders and public Calendar ICS feeds can be mixed. |
| `mode` | string | no | auto | Export every detected source, or restrict the run to one Google product. |
| `sheetTabs` | array | no | [] | Leave empty to export every tab. Add tab names such as 'Orders' or numeric gids such as '0'. Only applies to Sheets URLs. |
| `sheetRange` | string | no |  | Optional cell range such as A1:F200, A1:F, or A:F applied to each selected sheet tab. |
| `detectHeaders` | boolean | no | true | When on, the chosen row becomes the field names. When off, columns are named columnA, columnB, and so on. |
| `headerRow` | integer | no | 1 | 1-based row used as the header when header detection is on. |
| `sheetQuery` | string | no |  | Optional filter such as select A,B where C > 10 order by A. Uses the public Google Visualization query language for Sheets. |
| `includeFormulas` | boolean | no | false | Add a formulas object to sheet rows with the original formula for cells that contain one. XLSX path only. |
| `includeHyperlinks` | boolean | no | false | Add a hyperlinks object to sheet rows with the link target for cells that contain one. XLSX path only. |
| `includeSlideNotes` | boolean | no | true | Add the speaker notes text to each slide record. |
| `folderMaxDepth` | integer | no | 3 | How many subfolder levels to descend. 0 lists the root folder only; 3 lists root, children, grandchildren and great-grandchildren entries. |
| `calendarFrom` | string | no |  | Optional inclusive lower bound as YYYY-MM-DD or an ISO date-time. Events that end before this bound are skipped. |
| `calendarTo` | string | no |  | Optional inclusive upper bound as YYYY-MM-DD or an ISO date-time. Events that start after this bound are skipped. |
| `calendarExpandRecurrences` | boolean | no | false | When on, daily, weekly, monthly and yearly RRULE events become one record per occurrence inside the date window. |

5 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "startUrls": [
    "https://docs.google.com/spreadsheets/d/1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgvE2upms/edit"
  ]
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-workspace-public-exporter/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-workspace-public-exporter/runs" \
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
