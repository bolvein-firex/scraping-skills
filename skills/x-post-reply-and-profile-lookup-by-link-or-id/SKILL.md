---
name: x-post-reply-and-profile-lookup-by-link-or-id
description: "Resolve X post links or IDs into text, author, media, polls, quoted/parent posts, metrics, replies and reposters, or merge repliers and reposters into one deduplicated audience. Handles return public profile data. Output fields: text, author.username, createdAt, likeCount, viewCount and more, as JSON rows. Use it for requests like \"X post, reply\", or a CSV/JSON export of public X data."
---

# X Post, Reply & Engaged Audience Lookup by Link or ID

Resolve X post links or IDs into text, author, media, polls, quoted/parent posts, metrics, replies and reposters, or merge repliers and reposters into one deduplicated audience. Handles return public profile data.

- Actor: https://apify.com/vexaloom-labs/x-post-reply-and-profile-lookup-by-link-or-id (ID `vexaloom-labs~x-post-reply-and-profile-lookup-by-link-or-id`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/x-post-reply-and-profile-lookup-by-link-or-id/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [See client posts, metrics, and reply trails](https://www.youtube.com/shorts/KNhmHdh3ySA)

## When to use

Use this skill when the user wants:

- X post, reply
- a repeatable export of public X data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `text`: Text
- `author.username`: Author.username
- `createdAt`: Created At
- `likeCount`: Like Count
- `retweetCount`: Retweet Count
- `replyCount`: Reply Count
- `viewCount`: View Count
- `url`: Url

All 18 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `tweetUrls` | array | no |  | Paste the posts you want to collect. Provide at least one post link, post ID, x.com/i/web/status link, twitter.com link, profile link or bare handle (a profile input returns that… |
| `includeReplies` | boolean | no | true | Collect the replies X shows in the logged-out conversation, de-duplicated by reply ID. X exposes only part of a conversation to logged-out visitors; deeper public replies come… |
| `maxReplies` | integer | no | 20 | How many replies to collect for each post (0-500). X shows only a bounded part of a conversation to logged-out visitors, so large threads return fewer. |
| `includeRetweeters` | boolean | no | false | Collect the accounts that reposted each requested post from X's public repost list. The list can be incomplete and may not match the post's repost counter. |
| `maxRetweeters` | integer | no | 50 | How many reposting accounts to collect for each post (0-500). |
| `includeAudience` | boolean | no | false | Add one row per unique account that replied to or reposted any requested post, plus optional person-to-post rows. |
| `engagementTypes` | array | no | ["reply","quote","retweet"] | Which public engagement types feed the audience rows when the audience export is on. Quote authors require login on X and are currently not collected. |
| `maxPeoplePerTweet` | integer | no | 250 | Stop collecting each selected engagement type after this many unique people for a post (1-1000). |
| `maxUniquePeople` | integer | no | 1000 | Global cap after merging the same account across posts and engagement types (1-5000). |
| `includeAudienceEdges` | boolean | no | true | Add one engagement row per person, post and engagement type, with reply text and timestamps. Turn off for a compact people-only table. |
| `includeProfileDetails` | boolean | no | false | Attach a bounded public profile snapshot (bio, followers, verification) to audience person rows using X's public profile lookup. |
| `maxProfileLookups` | integer | no | 100 | Maximum unique people to enrich when profile enrichment is on (1-500). |
| `includeQuotedTweet` | boolean | no | true | When a collected post quotes another post, attach the quoted post's text, author and metrics. |
| `includeParentTweet` | boolean | no | true | When a collected post is a reply, attach the post it answers under parentTweet. |

3 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "tweetUrls": [
    "https://x.com/NASA/status/2107095768821576019"
  ],
  "maxReplies": 3
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~x-post-reply-and-profile-lookup-by-link-or-id/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~x-post-reply-and-profile-lookup-by-link-or-id/runs" \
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
