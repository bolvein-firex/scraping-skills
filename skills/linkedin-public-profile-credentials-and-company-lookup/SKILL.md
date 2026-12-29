---
name: linkedin-public-profile-credentials-and-company-lookup
description: "Look up public LinkedIn profiles by URL or username and get work history, education, skills, languages, certifications, publications, recommendations, recent posts, and the current employer's company details. No login or cookies needed. Output fields: name, headline, location, currentTitle, followersCount and more, as JSON rows. Use it for requests like \"LinkedIn public profile credentials\", or a CSV/JSON export of public LinkedIn data."
---

# LinkedIn Public Profile Credentials & Company Lookup

Look up public LinkedIn profiles by URL or username and get work history, education, skills, languages, certifications, publications, recommendations, recent posts, and the current employer's company details. No login or cookies needed.

- Actor: https://apify.com/xyrelith-data/linkedin-public-profile-credentials-and-company (ID `xyrelith-data~linkedin-public-profile-credentials-and-company`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/linkedin-public-profile-credentials-and-company-lookup/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- LinkedIn public profile credentials
- a repeatable export of public LinkedIn data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `headline`: Headline
- `location`: Location
- `currentTitle`: Current Title
- `currentCompany`: Company Data
- `followersCount`: Followers
- `connectionsCount`: Connections
- `dataQuality`: Data Quality
- `profileUrl`: Profile URL

All 27 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `profileUrls` | array | yes |  | LinkedIn profile URLs (`https://www.linkedin.com/in/username`) or bare usernames. Public profiles work best; normal profiles may require the anti-bot fallback. |
| `enrichCompany` | boolean | no | true | Fetch the current employer's public LinkedIn company page for extra detail (followers, offices, affiliated pages, similar pages, updates, founded, tagline, size, industry… |
| `maxPosts` | integer | no | 10 | Maximum number of recent public posts to include per profile. Set 0 to skip posts. |
| `pacing` | string | no | balanced | How long to wait between profiles. Use a slower pacing for large runs if LinkedIn starts refusing requests. |
| `useUnblocker` | boolean | no | true | Allow the final anti-bot fallback after LinkedIn returns a real block (999/403 or a sign-up wall). Profiles that load directly never use it. |
| `proxyConfiguration` | object | no |  | Optional Apify proxy used as a middle rung before the anti-bot fallback. Leave empty to go straight from a direct request to the fallback only when blocked. |

Example (`references/example-input.json`):

```json
{
  "profileUrls": [
    "https://www.linkedin.com/in/williamhgates"
  ],
  "enrichCompany": false,
  "maxPosts": 25
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~linkedin-public-profile-credentials-and-company/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/xyrelith-data~linkedin-public-profile-credentials-and-company/runs" \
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
