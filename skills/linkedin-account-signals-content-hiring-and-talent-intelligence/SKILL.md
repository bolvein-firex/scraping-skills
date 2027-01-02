---
name: linkedin-account-signals-content-hiring-and-talent-intelligence
description: "Analyze public LinkedIn account signals: company posts, hiring, employee growth, job function and seniority mix, x-ray people and news. Get evidence-backed account intelligence without login. Output fields: sourceName, companyName, whyNowScore, pathScore, matchScore and more, as JSON rows. Use it for requests like \"LinkedIn account signals\", or a CSV/JSON export of public LinkedIn data."
---

# LinkedIn Account Signals: Content, Hiring & Talent Intelligence

Analyze public LinkedIn account signals: company posts, hiring, employee growth, job function and seniority mix, x-ray people and news. Get evidence-backed account intelligence without login.

- Actor: https://apify.com/crawlyth-forge/account-signals-intelligence (ID `crawlyth-forge~account-signals-intelligence`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/linkedin-account-signals-content-hiring-and-talent-intelligence/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- LinkedIn account signals
- a repeatable export of public LinkedIn data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `sourceName`: Source Name
- `companyName`: Company Name
- `fullName`: Full Name
- `postText`: Post Text
- `openRolesTotal`: Open Roles Total
- `newRoles24h`: New Roles24h
- `whyNowScore`: Why Now Score
- `changeType`: Change Type
- `pathScore`: Path Score
- `matchScore`: Match Score
- `skill`: Skill

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | accountBrief | What to build: a content benchmark, account brief, hiring pulse, people-change watchlist, warm paths, buying committee, talent map or skill map. |
| `companyUrls` | array | no | [] | LinkedIn company URLs, showcase URLs or bare slugs, for example `https://www.linkedin.com/company/stripe/.` Used by contentBenchmark, accountBrief, hiringPulse and buyingCommittee. |
| `profileUrls` | array | no | [] | LinkedIn public profile URLs or bare /in/ slugs. Used by contentBenchmark and peopleChanges. |
| `companyDomains` | array | no | [] | Website domains to resolve to a public LinkedIn company page, for example stripe.com. Used by accountBrief. |
| `companyIds` | array | no | [] | Numeric LinkedIn company IDs for hiringPulse when you already know them. Company URLs are resolved automatically. |
| `companyNames` | array | no | [] | Company names for buyingCommittee x-ray searches when no company URL is available. |
| `maxPostsPerSource` | integer | no | 10 | contentBenchmark: maximum posts to analyse per company or profile. Public pages expose up to 10 company posts and up to 50 profile posts. |
| `postedAfter` | string | no |  | contentBenchmark: keep posts published at or after this date (ISO 8601, for example 2026-01-01). |
| `postedBefore` | string | no |  | contentBenchmark: keep posts published at or before this date (ISO 8601). |
| `includeReposts` | boolean | no | false | contentBenchmark: include reposted items in the post list and statistics. |
| `minReactions` | integer | no | 0 | contentBenchmark: drop posts whose public reaction count is below this number. Posts without a visible reaction count are dropped when this is set. |
| `maxPosts` | integer | no | 10 | accountBrief: maximum recent public posts to include in the content signals. |
| `daysBack` | integer | no | 30 | accountBrief: only count posts from the last N days. |
| `jobLocation` | string | no | Worldwide | accountBrief: location filter for the open-role counts, for example Worldwide, United States or London. |

24 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "companyUrls": [
    "https://www.linkedin.com/company/stripe/"
  ],
  "maxPostsPerSource": 3,
  "maxPosts": 25,
  "maxPathsPerTarget": 3,
  "maxPeoplePerCompany": 10,
  "maxPeople": 10,
  "sampleSize": 20,
  "maxItems": 10,
  "mode": "accountBrief"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxPosts` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~account-signals-intelligence/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~account-signals-intelligence/runs" \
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
