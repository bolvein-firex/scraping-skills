---
name: pinterest-pins-profiles-boards-and-idea-topics-scraper
description: "Collect Pinterest Pins, creator profiles, boards, board sections, idea topics, and search results in one cookieless actor, with filters for minimum saves, creator followers, verified accounts, shoppable Pins, and image-only results. Output fields: title, description, creatorFollowerCount, commentCount, likeCount and more, as JSON rows. Use it for requests like \"Pinterest pins, profiles, boards scraper\", or a CSV/JSON export of public Pinterest data."
---

# Pinterest Pins, Profiles, Boards & Idea Topics Scraper

Collect Pinterest Pins, creator profiles, boards, board sections, idea topics, and search results in one cookieless actor, with filters for minimum saves, creator followers, verified accounts, shoppable Pins, and image-only results.

- Actor: https://apify.com/nimbryxo-studio/pinterest-pins-profiles-boards-and-idea-topics (ID `nimbryxo-studio~pinterest-pins-profiles-boards-and-idea-topics`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/pinterest-pins-profiles-boards-and-idea-topics-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- Pinterest pins, profiles, boards scraper
- a repeatable export of public Pinterest data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `pinId`: Pin Id
- `title`: Title
- `description`: Description
- `creator`: Creator
- `creatorUsername`: Creator Username
- `creatorFollowerCount`: Creator Follower Count
- `boardName`: Board Name
- `imageUrl`: Image Url
- `linkUrl`: Link Url
- `saves`: Saves
- `createdAt`: Created At
- `mediaType`: Media Type
- `commentCount`: Comment Count
- `likeCount`: Like Count
- `reactionCount`: Reaction Count
- `reactionCounts`: Reaction Counts
- `detailAvailable`: Detail Available
- `idIsEncrypted`: Id Is Encrypted
- `sectionId`: Section Id
- `sectionTitle`: Section Title

All 28 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | searchPins | Choose the Pinterest use case. Every mode uses public Pinterest data and needs no login. |
| `startUrls` | array | no | [] | Mixed public Pinterest links for mode=`auto`. Unambiguous Pin, profile, board, board-section, idea, and search links are routed to the matching collector; unsupported links are… |
| `keywords` | array | no | [] | Words or phrases for search modes, for example `minimalist kitchen`. |
| `pinUrls` | array | no | [] | Public Pinterest Pin links or numeric IDs. Used by mode=`pinDetail` and `comments`. Opaque e1_ IDs from feeds are list-only and cannot be opened directly. |
| `usernames` | array | no | [] | Pinterest usernames, @usernames, or public profile links. |
| `boardUrls` | array | no | [] | Public board links, `username/board-name` paths, or a section link such as `https://www.pinterest.com/krity_s/home-decor/mens/`. |
| `ideaUrls` | array | no | [] | Public Pinterest idea-topic links, for example `https://www.pinterest.com/ideas/beauty/935541271955/`. |
| `ideaSlugs` | array | no | [] | Idea topic path pairs such as `beauty/935541271955`. Used when `mode=ideas`. |
| `maxItems` | integer | no | 50 | Maximum rows returned across all supplied inputs. |
| `maxPages` | integer | no | 10 | Maximum result pages to walk per feed (one page is about 25-50 Pins). |
| `language` | string | no | en | Pinterest UI language. It affects ranked search results and localized labels. |
| `minSaves` | integer | no |  | Keep Pins whose published save count is at least N. Pins without a published count pass through as unknown. |
| `minCreatorFollowers` | integer | no |  | Keep Pins whose public creator follower count reaches N. Unknown counts pass through. |
| `verifiedOnly` | boolean | no | false | Keep only rows where Pinterest explicitly reports a verified creator or profile. |

9 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "keywords": [
    "minimalist kitchen"
  ],
  "pinUrls": [
    "https://www.pinterest.com/pin/142567144448888376/"
  ],
  "usernames": [
    "nasa"
  ],
  "boardUrls": [
    "https://www.pinterest.com/nasa/ceres/"
  ],
  "ideaUrls": [
    "https://www.pinterest.com/ideas/beauty/935541271955/"
  ],
  "maxItems": 25,
  "maxPages": 1,
  "mode": "searchPins"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~pinterest-pins-profiles-boards-and-idea-topics/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~pinterest-pins-profiles-boards-and-idea-topics/runs" \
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
