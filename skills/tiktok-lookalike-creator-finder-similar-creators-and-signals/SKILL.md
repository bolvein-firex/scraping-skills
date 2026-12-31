---
name: tiktok-lookalike-creator-finder-similar-creators-and-signals
description: "Find TikTok creators similar to any seed account by walking TikTok's own related-video recommendations plus hashtag and sound co-occurrence, with shared-signal evidence, scores, audience stats and recent engagement. Output fields: rank, username, nickname, similarityScore, followers and more, as JSON rows. Use it for requests like \"TikTok lookalike creator\", or a CSV/JSON export of public TikTok data."
---

# TikTok Lookalike Creator Finder: Similar Creators & Signals

Find TikTok creators similar to any seed account by walking TikTok's own related-video recommendations plus hashtag and sound co-occurrence, with shared-signal evidence, scores, audience stats and recent engagement.

- Actor: https://apify.com/xyrelith-data/tiktok-lookalike-creator-finder (ID `xyrelith-data~tiktok-lookalike-creator-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/tiktok-lookalike-creator-finder-similar-creators-and-signals/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- TikTok lookalike creator
- a repeatable export of public TikTok data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `rank`: Rank
- `username`: Username
- `nickname`: Name
- `similarityScore`: Score
- `followers`: Followers
- `videoCount`: Videos
- `language`: Language
- `region`: Region
- `lastUploadAt`: Last upload
- `matchReason`: Why it matched
- `profileUrl`: Profile

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `seedCreators` | array | yes |  | TikTok creators to find lookalikes for. Paste handles (@khaby.lame), profile URLs or video URLs. One per line; duplicates are removed. |
| `depth` | string | no | 1 | 1 = creators TikTok recommends beside the seed's videos, plus creators posting under the seed's hashtags and sounds. |
| `maxCreators` | integer | no | 50 | Total ranked creators in the dataset, best match first. |
| `videosPerSeed` | integer | no | 3 | How many of each seed's recent videos to load for TikTok's related-video list. More videos give broader evidence and take longer. |
| `secondHopCandidates` | integer | no | 5 | Used only with depth 2: how many of the strongest first-hop creators to expand into a second hop. |
| `includeRelatedVideos` | boolean | no | true | Walk the related-video list TikTok shows beside each seed video. This is the strongest signal. |
| `includeHashtagSignals` | boolean | no | true | Read the public videos under the seed's most-used niche hashtags and add their authors as candidates. |
| `hashtagsPerSeed` | integer | no | 3 | How many of the seed's most-used niche hashtags to read. Generic tags such as #fyp and #viral are ignored. |
| `includeSoundSignals` | boolean | no | true | Read the public videos under the seed's most-used sounds and add their authors as candidates. |
| `soundsPerSeed` | integer | no | 2 | How many of the seed's most-used sounds to read. |
| `includeCreatorProfiles` | boolean | no | true | Open the strongest candidate profiles to fill region, account language, join date, bio link, seller flag and exact bio. Turn off for the fastest run. |
| `maxProfileEnrichments` | integer | no | 20 | How many top candidates get recent videos and (when enabled) a profile visit. Set 0 to return only discovery data. |
| `minFollowers` | integer | no | 0 | Drop creators below this follower count. 0 means no minimum. |
| `maxFollowers` | integer | no | 0 | Drop creators above this follower count. 0 means no maximum. |

7 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "seedCreators": [
    "https://www.tiktok.com/@brynn_ann/video/7715903247201996045"
  ],
  "maxCreators": 3,
  "videosPerSeed": 1,
  "secondHopCandidates": 1,
  "includeRelatedVideos": false,
  "hashtagsPerSeed": 1,
  "includeSoundSignals": false,
  "soundsPerSeed": 1,
  "includeCreatorProfiles": false,
  "maxProfileEnrichments": 0
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~tiktok-lookalike-creator-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~tiktok-lookalike-creator-finder/runs" \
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
