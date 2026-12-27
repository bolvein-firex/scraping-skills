---
name: op-gg-league-of-legends-tier-list-and-win-rate-tracker
description: "Read OP.GG League of Legends tier lists, champion stats and counters by region, rank, lane and patch, plus Riot Data Dragon champion profiles and OpenDota Dota 2 hero stats, matches and player ranks. Output fields: source, championName, tier, tierNumber, tierRank and more, as JSON rows. Use it for requests like \"OP.GG LoL tier list, riot champions\", or a CSV/JSON export of public OP.GG data."
---

# OP.GG LoL Tier List, Riot Champions & OpenDota Dota 2 Stats

Read OP.GG League of Legends tier lists, champion stats and counters by region, rank, lane and patch, plus Riot Data Dragon champion profiles and OpenDota Dota 2 hero stats, matches and player ranks.

- Actor: https://apify.com/dataspryva/op-gg-league-of-legends-tier-list-and-win-rate (ID `dataspryva~op-gg-league-of-legends-tier-list-and-win-rate`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/op-gg-league-of-legends-tier-list-and-win-rate-tracker/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [See which champions moved this patch](https://www.youtube.com/shorts/8n_zHdGyO-4)

## When to use

Use this skill when the user wants:

- OP.GG LoL tier list, riot champions
- a repeatable export of public OP.GG data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `championName`: Champion Name
- `tier`: Tier
- `tierNumber`: Tier Number
- `tierRank`: Tier Rank
- `rankChange`: Rank Change
- `winRate`: Win Rate
- `pickRate`: Pick Rate
- `banRate`: Ban Rate
- `region`: Region
- `rankTier`: Rank Tier
- `queueType`: Queue Type
- `patch`: Patch

All 64 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | tierList | What to fetch. OP.GG modes apply with source=opgg; OpenDota modes apply with source=opendota (legacy Dota inputs route automatically); championCatalog applies with source=riot. |
| `source` | string | no | opgg | Where to read data from. OP.GG is the default and keeps the original actor's behavior; legacy inputs that use a Dota 2 mode route to OpenDota automatically. |
| `queueType` | string | no | ranked | OP.GG queue to read (source=opgg). Classic applies to tierList and fullCounters; ARAM applies to championStats. |
| `region` | string | no | global | OP.GG server to read (source=opgg). Global combines every server OP.GG tracks. |
| `rankTier` | string | no | emerald_plus | OP.GG player rank filter (source=opgg). Champion stats mode uses the base tier for plus tiers (for example Emerald+ becomes Emerald). |
| `position` | string | no | ALL | OP.GG lane to read (source=opgg). ALL returns every lane; in fullCounters it uses each champion's primary lane. |
| `champions` | array | no |  | OP.GG champion names, keys or build URLs for mode=fullCounters (source=opgg), or champion names, keys, IDs or slugs to select and fetch full details for mode=championCatalog… |
| `heroes` | array | no |  | Dota 2 hero names, IDs or hero URLs for mode=heroMatchups (source=opendota). Example: Anti-Mage, 1, `https://www.dota2.com/hero/anti-mage.` |
| `patch` | string | no | latest | Read the latest or previous game patch for OP.GG tierList/fullCounters and Riot Data Dragon championCatalog. OP.GG Classic has no patch history and returns its current table. |
| `language` | string | no | en_US | Locale for Riot Data Dragon championCatalog records (source=riot). OP.GG and OpenDota data is English. |
| `minTier` | string | no | all | OP.GG tierList cutoff (source=opgg). OP is the strongest, then 1 through 5. Lower numbers keep stronger champions. |
| `period` | string | no | month | Time window for OP.GG champion statistics (source=opgg, mode=championStats). |
| `primaryAttr` | string | no | any | Filter Dota 2 heroes by primary attribute (source=opendota, mode=heroes or heroStats). |
| `attackType` | string | no | any | Filter Dota 2 heroes by attack type (source=opendota, mode=heroes or heroStats). |

8 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "maxItems": 20,
  "mode": "tierList"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 20, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~op-gg-league-of-legends-tier-list-and-win-rate/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~op-gg-league-of-legends-tier-list-and-win-rate/runs" \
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
