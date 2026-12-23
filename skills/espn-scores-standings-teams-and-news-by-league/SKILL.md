---
name: espn-scores-standings-teams-and-news-by-league
description: "Scrape ESPN scores, standings, rosters, player stats, schedules, news and odds across 36 leagues, plus Formula 1, NASCAR and IndyCar results and standings, Cricsheet cricket match data and StatMuse natural-language stat answers. Output fields: source, mode, sport, homeScore, awayScore and more, as JSON rows. Use it for requests like \"ESPN scores\", or a CSV/JSON export of public ESPN data."
---

# ESPN Scores & Stats plus F1, NASCAR, IndyCar and Cricket

Scrape ESPN scores, standings, rosters, player stats, schedules, news and odds across 36 leagues, plus Formula 1, NASCAR and IndyCar results and standings, Cricsheet cricket match data and StatMuse natural-language stat answers.

- Actor: https://apify.com/vexaloom-labs/espn-scores-standings-teams-and-news-by-league (ID `vexaloom-labs~espn-scores-standings-teams-and-news-by-league`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/espn-scores-standings-teams-and-news-by-league/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [The NBA slate, ready before tipoff](https://www.youtube.com/shorts/3l0-w6FeFis)

## When to use

Use this skill when the user wants:

- ESPN scores
- a repeatable export of public ESPN data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `mode`: Mode
- `sport`: Sport
- `league`: League
- `name`: Name
- `status`: Status
- `homeTeam`: Home Team
- `awayTeam`: Away Team
- `homeScore`: Home Score
- `awayScore`: Away Score
- `date`: Date

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | news | What to fetch. Racing and cricket sources share the intent modes results, qualifying, stats and currentRace. |
| `source` | string | no | auto | Which sports data source to use. 'auto' detects pasted URLs and otherwise keeps the original ESPN modes on ESPN. |
| `league` | string | no | nba | League, series or competition slug. ESPN leagues derive their sport automatically; source-specific leagues include NASCAR, IndyCar, OpenLigaDB and StatMuse leagues. |
| `leagues` | array | no |  | Optional multi-league override for modes that iterate leagues (scoreboard, odds, standings, teams, teamDetail, news, players, schedule, rankings), e.g. ["nba","nfl"]. |
| `urls` | array | no |  | Optional URLs to auto-detect source and entity, e.g. a formula1.com race URL or a StatMuse ask URL. Fills raceSlug/season/query/league when those fields are empty. |
| `datePreset` | string | no | today | Date window for scoreboard and odds. ESPN accepts one date per request, so ranges are fetched one day at a time. |
| `startDate` | string | no |  | First date for datePreset=custom, in YYYYMMDD or YYYY-MM-DD. Also used as a date filter for ESPN, OpenLigaDB and NHL inputs where applicable. |
| `endDate` | string | no |  | Last date for datePreset=custom (inclusive), in YYYYMMDD or YYYY-MM-DD. Maximum 366 days. Also used as a date filter for ESPN, OpenLigaDB and NHL inputs where applicable. |
| `season` | integer | no |  | Season year for standings, schedules, racing, OpenLigaDB and Cricsheet archives (e.g. 2025). Leave blank for the current season/default. |
| `seasonType` | string | no |  | Filter a team schedule by season phase (ignored for soccer schedules, which ESPN reports as one league season). |
| `matchType` | string | no |  | Cricket format for source=cricsheet. Leave blank for the latest Cricsheet archive. |
| `statType` | string | no | batting | Which cricket view to return for source=cricsheet mode=stats: batting innings, bowling innings or match results. |
| `query` | string | no |  | Plain-English sports question for source=statmuse, e.g. "LeBron James career points" or "Aaron Judge home runs 2025". |
| `raceSlug` | string | no |  | Formula1.com race slug for source=formula1 mode=results, e.g. australia or british-grand-prix. Leave blank to use the latest race in the season. |

20 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "includeTeamDetails": false,
  "maxItems": 25,
  "mode": "news"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~espn-scores-standings-teams-and-news-by-league/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/vexaloom-labs~espn-scores-standings-teams-and-news-by-league/runs" \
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
