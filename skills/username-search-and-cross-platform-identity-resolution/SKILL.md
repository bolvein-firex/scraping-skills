---
name: username-search-and-cross-platform-identity-resolution
description: "Search usernames across 400+ social networks with target-network filtering and per-site statuses, verify found profiles, optionally extract public profile details, then confirm which account on a specific platform truly belongs to a known profile using transparent, signal-based confidence scoring. Output fields: username, foundCount, verifiedCount, checkedCount and more, as JSON rows. Use it for requests like \"Username search\", or a CSV/JSON export of public Username data."
---

# Username Search & Cross-Platform Identity Resolution

Search usernames across 400+ social networks with target-network filtering and per-site statuses, verify found profiles, optionally extract public profile details, then confirm which account on a specific platform truly belongs to a known profile using transparent, signal-based confidence scoring.

- Actor: https://apify.com/nimbryxo-studio/username-search-and-cross-platform-identity (ID `nimbryxo-studio~username-search-and-cross-platform-identity`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/username-search-and-cross-platform-identity-resolution/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find company handles and review their matches](https://www.youtube.com/shorts/5BiPc08D-UE)

## When to use

Use this skill when the user wants:

- Username search
- a repeatable export of public Username data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `username`: Username
- `foundCount`: Found Count
- `verifiedCount`: Verified Count
- `checkedCount`: Checked Count

All 5 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | broadSearch | broadSearch: check usernames across networks (optionally filtered) and return every found profile with its status. |
| `usernames` | array | no |  | Usernames to search for (mode=broadSearch). Accepts one to 500, but only maxUsernames (default 100) are processed per run; the status message and record warnings report any… |
| `targetNetworks` | array | no |  | Limit the search/resolution to these networks. Omit to check the 410-site safe sweep (435 vendored sites minus 17 adult/NSFW and 8 known-false-positive sites; Reddit is only… |
| `includeNsfw` | boolean | no | false | When no targetNetworks are supplied, also check the 17 adult/NSFW sites in the site database. Off by default. |
| `includeUnreliable` | boolean | no | false | When no targetNetworks are supplied, also check the 8 sites that reported random control handles as found in live testing. Their results are marked unreliable. Off by default. |
| `verifyResults` | boolean | no | true | Re-open each found profile page. broadSearch drops dead URLs and keeps gated pages flagged; identityResolution marks every candidate with profileExists/verificationStatus and only… |
| `extractProfileFields` | boolean | no | false | Opt in to public profile details (display name, bio, avatar, location, follower count where the source exposes them) in both modes. |
| `maxUsernames` | integer | no | 100 | How many usernames a broadSearch run will process. Defaults to 100; raise it to 500 for larger batches. |
| `maxConcurrency` | integer | no | 2 | How many usernames are searched at the same time in broadSearch. Lower this on a small-memory run. |
| `requestTimeoutSecs` | integer | no | 20 | Per-site timeout for existence checks and profile verification. |
| `sourceProfile` | object | no |  | The known account to resolve against (mode=identityResolution). Example: {"platform": "github", "handle": "torvalds"}. The legacy `profile` key is still accepted. |
| `sourceOverrides` | object | no |  | Optional manual displayName/bio/avatarUrl for the source profile, used when the source platform cannot be read or to supplement missing data. |
| `candidateMode` | string | no | discover | discover: auto-generate candidates via search + username-variation heuristics. verify: score only the candidateHandles you supply. |
| `candidateHandles` | array | no | [] | Handles to verify against the source profile on the single target network (required when candidateMode is 'verify'). Capped at 60 to keep existence checks bounded. |

2 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "usernames": [
    "torvalds"
  ],
  "targetNetworks": [
    "GitHub"
  ],
  "maxUsernames": 1,
  "maxConcurrency": 1,
  "requestTimeoutSecs": 15,
  "sourceProfile": {
    "platform": "github",
    "handle": "torvalds"
  },
  "mode": "broadSearch"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~username-search-and-cross-platform-identity/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~username-search-and-cross-platform-identity/runs" \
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
