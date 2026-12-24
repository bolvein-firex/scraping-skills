---
name: official-mlb-team-schedule-and-stat-line-scraper
description: "Get MLB hitting, pitching and fielding lines, rosters, schedules and standings, plus Baseball Savant Statcast expected stats, sprint speed and percentile ranks, and FanGraphs leaderboards with WAR and advanced metrics by season. Output fields: source, playerName, teamName, gamePk, officialDate and more, as JSON rows. Use it for requests like \"MLB stats, statcast scraper\", or a CSV/JSON export of public MLB data."
---

# MLB Stats, Statcast & FanGraphs Leaderboard Scraper

Get MLB hitting, pitching and fielding lines, rosters, schedules and standings, plus Baseball Savant Statcast expected stats, sprint speed and percentile ranks, and FanGraphs leaderboards with WAR and advanced metrics by season.

- Actor: https://apify.com/dataspryva/official-mlb-team-schedule-and-stat-line-scraper (ID `dataspryva~official-mlb-team-schedule-and-stat-line-scraper`)
- n8n workflow for the same Actor: https://scraperfinder.com/n8n/official-mlb-team-schedule-and-stat-line-scraper/
- Example input: `references/example-input.json`
- Input schema: `references/input-schema.json`
- Output fields: `references/output-fields.json`

Short video breakdown:
- [Stop copying baseball game logs by hand](https://www.youtube.com/shorts/srC1eEWh3HA)

## When to use

Use this skill when the user wants:

- MLB stats, statcast scraper
- a repeatable export of public MLB data as CSV or JSON

Do not use it for private, login-protected or paywalled data.

## What it returns

One JSON row per result. Columns from the Actor's dataset schema:

- `source`: Source
- `playerName`: Player Name
- `teamName`: Team Name
- `gamePk`: Game Pk
- `officialDate`: Official Date
- `mode`: Mode
- `war`: War
- `xBA`: X BA
- `xwOBA`: Xw OBA
- `homeRuns`: Home Runs
- `era`: Era

All 12 declared fields: `references/output-fields.json`.

## Inputs

| Field | Type | Required | Default | Notes |
|---|---|---|---|---|
| `mode` | string | yes | getPlayerStats | What to fetch. Nine modes cover teams, players/rosters, player stats, game logs, schedules, standings, box scores, leaders, and reference data. |
| `seasons` | array | no | [] | Season years, e.g. 2024 or 2025. Leave empty for the current season. Stats cover 1876 onward; schedules cover 1901 onward. |
| `teamIds` | array | no | [] | Filter by MLB team IDs (147 = Yankees), team names (Yankees), abbreviations (NYY), or team URLs (`https://www.mlb.com/yankees`). Leave empty for all teams. |
| `playerIds` | array | no | [] | MLB player IDs, e.g. 660271 for Shohei Ohtani. Used by players, player stats, and game log modes. Use Search query to find a player ID by name. |
| `gamePks` | array | no | [] | MLB game IDs (gamePk), e.g. 822974. Used by mode=getBoxscore. Leave empty to derive games from seasons, dates, or teams. |
| `startDate` | string | no |  | Start date in YYYY-MM-DD format. Used by schedule, box score, and player stats (statType=byDateRange). A single date can be set in either date field. |
| `endDate` | string | no |  | End date in YYYY-MM-DD format. Used by schedule, box score, and player stats (statType=byDateRange). |
| `statGroup` | string | no | hitting | Which stat category to return for players, player stats, game logs, box scores, and leaders. |
| `statType` | string | no | season | Scope for mode=getPlayerStats. Season, career, and date-range stats work for the whole player pool; season-by-season, month, day-of-week, and home/away splits require playerIds or… |
| `rosterType` | string | no | active | Which roster to return for mode=getPlayers when teamIds is set. |
| `searchQuery` | string | no |  | Find players by name for mode=getPlayers, e.g. Ohtani or Aaron Judge. Returns up to 50 matching players. |
| `leagueId` | string | no | both | Filter standings and leaders to the American League, National League, or both. |
| `gameType` | string | no | R | Filter games and stats by game type. Regular season is R; other codes include spring training (S), wild card (F), division series (D), league championship (L), World Series (W)… |
| `leaderCategory` | string | no | homeRuns | Stat category for mode=getLeaders. Choose a category that belongs to the selected stat group, e.g. |

4 more optional fields on the Actor's Input tab.

Example (`references/example-input.json`):

```json
{
  "mode": "getPlayers",
  "maxItems": 25,
  "searchQuery": "head of growth"
}
```

The input passes the Actor's input schema (checked at every publish). First run: `maxItems` = 25, small enough for the 300-second sync wait; raise it once the rows look right.

## Run it

Set `APIFY_TOKEN`, then call the synchronous endpoint for small and medium runs (it waits up to 300 seconds):

```bash
curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~official-mlb-team-schedule-and-stat-line-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d @references/example-input.json > output.json
```

Or with Node 18+: `node scripts/run.mjs [input.json]`.

For large runs, start an async run and read its dataset when it finishes:

```bash
RUN=$(curl -s -X POST "https://api.apify.com/v2/acts/dataspryva~official-mlb-team-schedule-and-stat-line-scraper/runs" \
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
