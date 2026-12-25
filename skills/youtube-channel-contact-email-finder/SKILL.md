---
name: youtube-channel-contact-email-finder
description: "Find publicly listed contact emails for YouTube channels by scanning About pages, linked websites, recent video descriptions, and link hubs. Supports channel URLs, @handles, channel IDs, video URLs, and keyword search. No login or API key needed. Output fields: handle, name, url, primaryEmail, emails and more, as JSON rows. Use it for requests like \"YouTube channel email finder\", \"influencer contact emails\", or a CSV/JSON export of public YouTube data."
---

# YouTube Channel Contact Email Finder

Find publicly listed contact emails for YouTube channels by scanning About pages, linked websites, recent video descriptions, and link hubs. Supports channel URLs, @handles, channel IDs, video URLs, and keyword search. No login or API key needed.

- Actor: https://apify.com/nimbryxo-studio/youtube-channel-contact-email-finder (ID `nimbryxo-studio~youtube-channel-contact-email-finder`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/youtube-channel-contact-email-finder/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Find the creator emails your search missed](https://www.youtube.com/shorts/3zo7idHTMJA)

## When to use

Use this skill when the user wants:

- YouTube channel email finder
- influencer contact emails
- a repeatable export of public YouTube data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `channelId`: Channel ID
- `handle`: Handle
- `name`: Channel name
- `url`: Channel URL
- `subscriberCount`: Subscribers
- `country`: Country
- `primaryEmail`: Primary email
- `emailSource`: Email source
- `emails`: All emails
- `hasHiddenEmail`: Hidden email gate
- `websiteCandidate`: Website
- `links`: Links
- `socials`: Socials

All 16 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | channels | Choose whether to scrape the channels you provide or discover channels from search queries. |
| `channels` | array | no |  | YouTube channel URLs, @handles, UC... channel IDs, or video URLs (mode=channels). Video URLs resolve to their channel. |
| `searchQueries` | array | no |  | Keywords used to discover channels through YouTube search (mode=search). Each query returns up to about 20 channels; duplicates and maxChannels are applied across queries. |
| `maxChannels` | integer | no | 100 | Maximum number of unique channels processed per run, across both modes. |
| `includeWebsite` | boolean | no | true | Visit up to two linked websites (home, contact/about pages and common paths) and one link-in-bio hub per channel. |
| `includeVideoDescriptions` | boolean | no | true | Read the descriptions of the latest five videos on each channel. |
| `onlyWithEmail` | boolean | no | false | When enabled, channels with no public email are left out of the dataset. Error records are still reported. |
| `emailDomains` | array | no |  | Optional list of domains to keep, for example brand.com or gmail.com. Leave empty to keep every discovered email. |
| `maxEmailsPerChannel` | integer | no | 5 | Upper bound on the emails returned for each channel. The highest-value public contact is chosen as primaryEmail. |
| `proxyConfiguration` | object | no |  | Optional. The actor works without a proxy; set this only when your runs need a specific Apify Proxy connection. |

Example (`references/example-input.json`):

```json
{
  "channels": [
    "@mkbhd",
    "@LinusTechTips"
  ],
  "maxChannels": 2,
  "searchQueries": [
    "gaming setup",
    "mechanical keyboard"
  ],
  "mode": "channels"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~youtube-channel-contact-email-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~youtube-channel-contact-email-finder/runs" \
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
