---
name: facebook-url-to-id-and-entity-resolver
description: "Resolve public Facebook URLs to numeric IDs and entity details without login: Pages, profiles, groups, posts, videos, reels, photos and Ad Library ads. Returns canonical links, owner IDs, names, usernames, member counts and audit statuses. Output fields: name, username, canonicalUrl, status and more, as JSON rows. Use it for requests like \"Facebook URL to ID\", or a CSV/JSON export of public Facebook data."
---

# Facebook URL to ID & Entity Resolver

Resolve public Facebook URLs to numeric IDs and entity details without login: Pages, profiles, groups, posts, videos, reels, photos and Ad Library ads. Returns canonical links, owner IDs, names, usernames, member counts and audit statuses.

- Actor: https://apify.com/xyrelith-data/fb-url-id-resolver (ID `xyrelith-data~fb-url-id-resolver`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/facebook-url-to-id-and-entity-resolver/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Facebook URL to ID
- a repeatable export of public Facebook data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `entityType`: Type
- `name`: Name
- `numericId`: ID
- `username`: Username
- `canonicalUrl`: Canonical URL
- `status`: Status

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `urls` | array | no | [] | One public Facebook link per line. Pages, profiles, groups, group posts, Page posts and permalinks, videos, watch links, Reels, photos, events, Ad Library links, fb.watch and… |
| `ids` | array | no | [] | Optional numeric Facebook IDs (Page, profile, group, post, video, Reel or photo). Each ID is resolved to its canonical URL and entity type, so a list of IDs can be audited or… |
| `includeMetadata` | boolean | no | true | Add Page category, followers and talking-about counts; group privacy, exact member count, activity, creation date, description, rules count, locations and tags; post text and… |
| `maxItems` | integer | no | 100 | Hard cap on returned records. One record is emitted for every unique input, and duplicate inputs resolving to the same entity are collapsed. |

Example (`references/example-input.json`):

```json
{
  "urls": [
    "https://www.facebook.com/nintendo"
  ],
  "includeMetadata": false,
  "maxItems": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~fb-url-id-resolver/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~fb-url-id-resolver/runs" \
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
