---
name: x-community-notes-dataset-explorer
description: "Explore X's official public Community Notes snapshots without a login: look up notes by note, post or contributor, search note text, export note ratings and aggregates, and read live post text plus status, cited sources, reason flags and contributor enrollment rows. Output fields: classification, currentStatus, createdAt, citedUrlCount, ratingCount and more, as JSON rows. Use it for requests like \"X community notes dataset explorer\", or a CSV/JSON export of public X data."
---

# X Community Notes Dataset Explorer

Explore X's official public Community Notes snapshots without a login: look up notes by note, post or contributor, search note text, export note ratings and aggregates, and read live post text plus status, cited sources, reason flags and contributor enrollment rows.

- Actor: https://apify.com/xyrelith-data/twitter-community-notes (ID `xyrelith-data~twitter-community-notes`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/x-community-notes-dataset-explorer/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- X community notes dataset explorer
- a repeatable export of public X data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `noteId`: Note Id
- `postId`: Post Id
- `classification`: Classification
- `currentStatus`: Current Status
- `createdAt`: Created At
- `citedUrlCount`: Cited Url Count
- `summary`: Summary
- `ratingCount`: Rating Count
- `postAuthorHandle`: Post Author Handle

All 33 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | no | latestNotes | What to look up in X's public Community Notes snapshot. Every mode reads the official cumulative snapshot files; none needs a login. |
| `noteIds` | array | no |  | Numeric note IDs to look up (mode = noteLookup) or note IDs whose individual rating rows to export (mode = ratingsLookup). Also accepts x.com/i/birdwatch/n/ links. |
| `postIds` | array | no |  | Post IDs or x.com / twitter.com status URLs to look up (mode = postLookup). Returns every note attached to each post, newest first within the post. |
| `contributorIds` | array | no |  | Pseudonymous Community Notes participant IDs (mode = contributorLookup). Returns the enrollment row and the contributor's notes. X does not publish contributor handles. |
| `keyword` | string | no |  | Case-insensitive text to find in note summaries (mode = keywordSearch). It also filters noteLookup, postLookup and contributorLookup results when set. |
| `classification` | string | no | all | Keep misleading notes, not-misleading notes, or both. |
| `currentStatus` | array | no |  | Keep notes whose current status is one of these values. Multi-select; empty means any status. Needs Include status turned on. |
| `dateFrom` | string | no |  | Only notes created on or after this date (YYYY-MM-DD, UTC). |
| `dateTo` | string | no |  | Only notes created on or before this date (YYYY-MM-DD, inclusive, UTC). |
| `misleadingReasons` | array | no |  | Keep notes with at least one selected misleading reason flag. Empty means no filter. 2026 collaborative notes carry no reason flags. |
| `notMisleadingReasons` | array | no |  | Keep notes with at least one selected not-misleading reason flag. Empty means no filter. |
| `mediaNotesOnly` | boolean | no | false | Keep only notes attached to an image or video instead of post text. |
| `collaborativeNotesOnly` | boolean | no | false | Keep only notes written in the newer collaborative-note format. |
| `lockedOnly` | boolean | no | false | Keep only notes whose status is locked by the scoring system. Needs Include status turned on. |

9 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "noteLookup",
  "noteIds": [
    "2117433658881794049",
    "2019355301393134027",
    "2019781209187029053"
  ],
  "includeStatus": false,
  "searchScope": "recent",
  "maxItems": 25,
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~twitter-community-notes/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~twitter-community-notes/runs" \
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
