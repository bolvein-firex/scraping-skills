---
name: google-maps-owner-updates-offers-and-events-monitor
description: "Collect the updates, offers and events a business publishes on Google Maps. Search a market or paste place links, read post text, dates, photos, videos and call-to-action buttons, audit posting activity, and emit only new posts on scheduled runs. Output fields: status, businessName, title, text, publishedAt and more, as JSON rows. Use it for requests like \"Google Maps owner updates, offers\", or a CSV/JSON export of public Google Maps data."
---

# Google Maps Owner Updates, Offers & Events Monitor

Collect the updates, offers and events a business publishes on Google Maps. Search a market or paste place links, read post text, dates, photos, videos and call-to-action buttons, audit posting activity, and emit only new posts on scheduled runs.

- Actor: https://apify.com/xyrelith-data/google-maps-business-posts (ID `xyrelith-data~google-maps-business-posts`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/google-maps-owner-updates-offers-and-events-monitor/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Google Maps owner updates, offers
- a repeatable export of public Google Maps data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `postType`: postType
- `status`: status
- `businessName`: businessName
- `title`: title
- `text`: text
- `publishedAt`: publishedAt
- `ctaLabel`: ctaLabel
- `daysSinceLastPost`: daysSinceLastPost
- `searchTerm`: searchTerm

All 62 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `placeInputs` | array | no | [] | One business per line. A Google Maps place link (full or maps.app.goo.gl short link), a Place ID (ChIJ...), a CID, a 0x...:0x... |
| `searchTerms` | array | no | [] | Business types or keywords to search on Google Maps, for example "dentist" or "car dealership". Each term is combined with the location below. |
| `location` | string | no |  | A city, region or address added to every search term (for example "Austin, TX"). You can also enter coordinates as "lat,lng" to anchor the map. |
| `maxPlacesPerSearch` | integer | no | 10 | How many businesses Google Maps lists first for each search term are read. |
| `maxPostsPerPlace` | integer | no | 10 | How many of the newest posts are read for each business. This is the reading window; the post type and date filters are applied inside it. |
| `postTypes` | array | no | [] | Only deliver these kinds of post. Leave empty for every kind. |
| `postedWithinDays` | integer | no | 0 | Deliver only posts published in the last N days. Use 0 for posts of any age. |
| `maxItems` | integer | no | 500 | Stop after this many rows. Summary rows count toward the limit, and a summary row is written before that business's posts. |
| `includePosts` | boolean | no | true | Write one row per post. Turn this off for an activity-only audit. |
| `includePlaceSummaries` | boolean | no | true | Write one activity row per business, including businesses with no posts. A business with no posts gets a zero-post row, never an error. |
| `onlyNewPosts` | boolean | no | false | Monitor mode. Posts already delivered under the same monitor name are skipped, so a scheduled run reports only what is new. |
| `monitorName` | string | no | default | Use a different name for each independent schedule or market you monitor. The name keeps their seen-post histories separate. |
| `language` | string | no | en | Language code for Google Maps labels, categories and relative dates (for example en, es, de, pt-BR). The businesses' own post text is never translated. |
| `country` | string | no | us | Two-letter country code Google answers for (for example us, gb, au). Use the businesses' country for the local view. |

Example (`references/example-input.json`):

```json
{
  "placeInputs": [
    "ChIJG8JxzsbHwoARAywbA13iB5E"
  ],
  "maxPlacesPerSearch": 3,
  "maxPostsPerPlace": 2,
  "maxItems": 25,
  "location": "New York, NY"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-maps-business-posts/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~google-maps-business-posts/runs" \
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
