---
name: bulk-email-deliverability-and-smtp-verification
description: "Verify email lists with syntax, MX and A/AAAA fallback, disposable and role-based detection, typo suggestions, SPF/DMARC/DKIM domain health, best-effort SMTP mailbox probes, catch-all detection, risk scoring and a recommended action per address. Output fields: email, verdict, confidence, riskLevel, recommendedAction and more, as JSON rows. Use it for requests like \"Bulk email deliverability\", or a CSV/JSON export of public Bulk data."
---

# Bulk Email Deliverability & SMTP Verification

Verify email lists with syntax, MX and A/AAAA fallback, disposable and role-based detection, typo suggestions, SPF/DMARC/DKIM domain health, best-effort SMTP mailbox probes, catch-all detection, risk scoring and a recommended action per address.

- Actor: https://apify.com/nimbryxo-studio/bulk-email-deliverability-and-smtp-verification (ID `nimbryxo-studio~bulk-email-deliverability-and-smtp-verification`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/bulk-email-deliverability-and-smtp-verification/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Check hiring contact emails before outreach](https://www.youtube.com/shorts/1JEKtYkrUQY)

## When to use

Use this skill when the user wants:

- Bulk email deliverability
- a repeatable export of public Bulk data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `email`: Email
- `verdict`: Verdict
- `confidence`: Confidence
- `riskLevel`: Risk
- `recommendedAction`: Action
- `mxProvider`: MX Provider
- `didYouMean`: Did You Mean
- `reason`: Reason

All 33 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `emails` | array | no |  | One email address per item. You can paste a list here or use the text box below; if both are filled, the actor verifies both. Duplicates are removed case-insensitively. |
| `emailsText` | string | no |  | Paste a list separated by new lines, commas, semicolons or spaces. Useful for CSV exports and email lists. |
| `datasetId` | string | no |  | Optional Apify dataset ID. The actor reads one email per item from datasetEmailField, verifies those addresses, and can carry the original columns into each record. |
| `datasetEmailField` | string | no | email | Column name that holds the email address when datasetId is set. |
| `includeSourceFields` | boolean | no | false | When reading from a dataset, include the original row in sourceData so you can join the verification result back to your CRM export. |
| `verificationDepth` | string | no | standard | Basic checks syntax, MX records and the A/AAAA fallback. Standard adds disposable, role-based, free-provider and domain-health checks. |
| `concurrency` | integer | no | 10 | How many addresses are checked in parallel. Higher is faster, but mail servers may rate-limit SMTP probes. |
| `maxEmails` | integer | no | 10000 | Upper bound on unique addresses to verify in one run. Anything beyond this is skipped and reported in the run summary. |
| `maxEmailsPerDomain` | integer | no | 100 | Cap on addresses verified for the same domain. Extra addresses get an 'unknown' record explaining the cap instead of hammering one mail server. |
| `smtpTimeout` | number | no | 10 | Connect and response timeout for each SMTP probe. Use a lower value for fast scans and a higher value for slow mail servers. |
| `maxRetries` | integer | no | 2 | Extra attempts for temporary DNS, connection and SMTP 4xx failures, using exponential backoff. |
| `checkSmtp` | boolean | no | false | Run the best-effort SMTP mailbox probe even at basic or standard depth. Deep depth already includes it. |
| `checkCatchAll` | boolean | no | false | Probe a random address to detect catch-all domains. Implies SMTP probing. Deep depth already includes it. |
| `includeDomainHealth` | boolean | no | true | Add SPF, DMARC policy and common DKIM selector findings for each domain at standard or deep depth. |

Example (`references/example-input.json`):

```json
{
  "emails": [
    "test@gmail.com"
  ],
  "verificationDepth": "basic"
}
```

The input passes the Actor's input schema (checked at every publish). The run size follows the number of inputs you pass.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~bulk-email-deliverability-and-smtp-verification/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/nimbryxo-studio~bulk-email-deliverability-and-smtp-verification/runs" \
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
