---
name: aws-open-data-registry-datasets-s3-arns-and-tutorials
description: "Export the Registry of Open Data on AWS as structured dataset rows with managing organization, license, tags, update cadence, S3/SNS ARNs, regions, access flags, tutorials and tools. Filter by keyword, tag, organization, license and region. Output fields: name, managedBy, updateFrequency, resourceCount, regionCount and more, as JSON rows. Use it for requests like \"AWS open data registry\", or a CSV/JSON export of public AWS data."
---

# AWS Open Data Registry: Datasets, S3 ARNs & Tutorials

Export the Registry of Open Data on AWS as structured dataset rows with managing organization, license, tags, update cadence, S3/SNS ARNs, regions, access flags, tutorials and tools. Filter by keyword, tag, organization, license and region.

- Actor: https://apify.com/crawlyth-forge/aws-open-data-registry-scraper (ID `crawlyth-forge~aws-open-data-registry-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/aws-open-data-registry-datasets-s3-arns-and-tutorials/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

## When to use

Use this skill when the user wants:

- AWS open data registry
- a repeatable export of public AWS data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `name`: Name
- `managedBy`: Managed By
- `updateFrequency`: Update Frequency
- `resourceCount`: Resource Count
- `regionCount`: Region Count
- `registryEntryLastModified`: Registry Entry Last Modified
- `deprecated`: Deprecated

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | catalog | `catalog` reads the full registry index, `resources` emits one row per S3 bucket, SNS topic or CloudFront distribution, `recent` returns the newest entries, `detail` reads… |
| `datasetIds` | array | no | [] | Registry slugs such as `1000-genomes`, registry page URLs such as `https://registry.opendata.aws/1000-genomes/`, or hosted YAML URLs. Invalid entries are skipped and reported. |
| `keyword` | string | no |  | Case-insensitive search over dataset name, description, tags, managing organization, license and ADX categories. |
| `tags` | array | no |  | Registry tags or substrings such as `climate`, `satellite imagery`, `genomics`, `aws-pds`. |
| `tagMatch` | string | no | any | Whether a dataset must carry any one requested tag or all of them. |
| `organizations` | array | no |  | Case-insensitive substrings of the managing organization, e.g. `NASA`, `NOAA`, `PhysioNet`. |
| `licenses` | array | no |  | Case-insensitive substrings of the license text or URL, e.g. `CC BY 4.0`, `Open Data Commons`, `MIT`. |
| `regions` | array | no |  | S3/SNS regions such as `us-east-1`, `us-west-2`, `eu-central-1`. A dataset matches when one of its resources is in any requested region. |
| `updateFrequency` | string | no |  | Free-text match against the published update cadence, e.g. `daily`, `monthly`, `not updated`, `as needed`. |
| `updateFrequencyCategory` | string | no |  | Normalized cadence derived from the published free-text value. |
| `resourceType` | string | no |  | Keep datasets that expose this resource type; in `resources` mode only rows of this type are emitted. |
| `requesterPaysOnly` | boolean | no | false | Keep only datasets or resources whose S3 bucket is marked Requester Pays. |
| `controlledAccessOnly` | boolean | no | false | Keep only datasets or resources that publish a controlled-access request link. |
| `adxOnly` | boolean | no | false | Keep only datasets with registry ADX categories. |

15 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 25,
  "mode": "catalog",
  "keyword": "coffee shop"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~aws-open-data-registry-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/crawlyth-forge~aws-open-data-registry-scraper/runs" \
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
