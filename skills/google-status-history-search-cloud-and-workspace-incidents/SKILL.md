---
name: google-status-history-search-cloud-and-workspace-incidents
description: "Collect Google Search ranking updates, Google Cloud incidents, Google Workspace outages and Security Products or Looker incidents in one schema, with start and end times, duration, severity, affected products and locations, and every status update. Output fields: source, title, begin, durationText, statusImpact and more, as JSON rows. Use it for requests like \"Google status history\", or a CSV/JSON export of public Google Search data."
---

# Google Status History: Search, Cloud & Workspace Incidents

Collect Google Search ranking updates, Google Cloud incidents, Google Workspace outages and Security Products or Looker incidents in one schema, with start and end times, duration, severity, affected products and locations, and every status update.

- Actor: https://apify.com/crawlyth-forge/google-status-updates-history (ID `crawlyth-forge~google-status-updates-history`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-status-history-search-cloud-and-workspace-incidents/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Match your traffic dip to status incidents](https://www.youtube.com/shorts/GrX-Qwv53Tk)

## When to use

Use this skill when the user wants:

- Google status history
- a repeatable export of public Google Search data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `title`: Title
- `begin`: Begin
- `durationText`: Duration Text
- `incidentType`: Incident Type
- `statusImpact`: Status Impact

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `sources` | array | no | ["search","cloud","workspace"] | Pick one or more official Google dashboards. Search covers ranking, crawling, indexing and serving; Cloud covers GCP products and regions; Workspace covers Gmail, Drive, Meet and… |
| `mode` | string | no | history | History returns incidents in the date range, reading each product's history page for older entries. |
| `dateFrom` | string | no |  | Start of the incident range in YYYY-MM-DD or an ISO timestamp. Leave empty to use the last 90 days in history mode, or no lower bound in monitoring mode. |
| `dateTo` | string | no |  | End of the incident range in YYYY-MM-DD or an ISO timestamp. Leave empty to include everything up to now. |
| `products` | array | no | [] | Optional product, service or app names such as Gmail, Google Compute Engine, Cloud Run or Ranking. Matching is case-insensitive and partial. |
| `incidentTypes` | array | no | ["ranking-update","service-incident"] | Ranking updates are the Search algorithm announcements (core, spam, reviews, Discover and similar). |
| `rankingUpdateTypes` | array | no | [] | Optional filter for Search ranking updates only. Selecting a kind returns only ranking updates of that kind; leave empty for all ranking updates and service incidents. |
| `severities` | array | no | [] | Optional severity filter. Severity comes from Google's severity value or the worst status icon in the incident timeline: information=low, disruption=medium, outage=high. |
| `onlyOngoing` | boolean | no | false | Return only incidents that have started and have no end time yet. |
| `maxItems` | integer | no | 100 | Stop after this many incidents. History mode fetches one detail page per returned incident beyond the live feed. |
| `sort` | string | no | newest | Newest first is best for updates and monitoring; oldest first is best for full timelines and research. |
| `monitoringStateKey` | string | no |  | Optional name for this monitor. Leave empty to derive a key from the filters, so separate schedules keep separate state. |

Example (`references/example-input.json`):

```json
{
  "sources": [
    "search"
  ],
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-status-updates-history/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~google-status-updates-history/runs" \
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
