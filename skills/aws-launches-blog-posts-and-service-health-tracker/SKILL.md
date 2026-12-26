---
name: aws-launches-blog-posts-and-service-health-tracker
description: "Track AWS What's New launches, blog posts, public service health and new-item alerts. Filter by service, category, region, keyword or date; monitor mode persists state and emits only new items. Output fields: headline, title, service, region, status and more, as JSON rows. Use it for requests like \"AWS launches, blog posts\", or a CSV/JSON export of public AWS data."
---

# AWS Launches, Blog Posts & Service Health Tracker

Track AWS What's New launches, blog posts, public service health and new-item alerts. Filter by service, category, region, keyword or date; monitor mode persists state and emits only new items.

- Actor: https://apify.com/crawlyth-forge/aws-launches-health-scraper (ID `crawlyth-forge~aws-launches-health-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/aws-launches-blog-posts-and-service-health-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- AWS launches, blog posts
- a repeatable export of public AWS data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `headline`: Headline
- `title`: Title
- `service`: Service
- `region`: Region
- `status`: Status
- `publishedAt`: Published At
- `lastUpdatedAt`: Last Updated At

All 9 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | whatsNew | What to collect. |
| `maxItems` | integer | no | 50 | Maximum records to emit in this run. |
| `locale` | string | no | en_US | Content locale for What's New and blog directory requests. (mode=whatsNew, mode=blogs) |
| `dateFrom` | string | no |  | Only items published on or after this date (YYYY-MM-DD or ISO 8601). |
| `dateTo` | string | no |  | Only items published on or before this date (YYYY-MM-DD or ISO 8601). |
| `keywords` | array | no | [] | Search terms. Multiple keywords are searched separately and results are merged. (mode=whatsNew, mode=blogs, mode=monitor) |
| `whatsNewServices` | array | no | [] | What's New service tags, e.g. amazon-ec2, aws-lambda, amazon-s3, amazon-bedrock, or short names like ec2 or lambda. Multiple services are merged. (mode=whatsNew) |
| `whatsNewCategories` | array | no | [] | Category slugs or names, e.g. compute, analytics, artificial-intelligence, security-identity-and-compliance, storage. (mode=whatsNew) |
| `whatsNewRegions` | array | no | [] | Region codes or names mentioned in an announcement, e.g. us-east-1, eu-west-1, Tokyo, N. Virginia. (mode=whatsNew) |
| `includeBodyText` | boolean | no | true | Add the plain-text announcement body to each What's New record. (mode=whatsNew) |
| `blogs` | array | no | [] | AWS blog slugs or URLs, e.g. aws, compute, machine-learning, security, architecture, big-data, database, devops, storage, containers. (mode=blogs) |
| `blogAuthors` | array | no | [] | Author names to match against the post's contributors, e.g. Rodolfo Brenes. Multiple names are merged. (mode=blogs) |
| `blogTags` | array | no | [] | Post tag slugs, e.g. generative-ai, amazon-bedrock, security-blog. Multiple tags are merged. (mode=blogs) |
| `blogCategories` | array | no | [] | Technology categories, e.g. ai-ml, security-identity-compliance, compute, databases, analytics, devtools. (mode=blogs) |

12 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "includeBodyText": false,
  "includeEventLog": false,
  "mode": "whatsNew"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~aws-launches-health-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~aws-launches-health-scraper/runs" \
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
