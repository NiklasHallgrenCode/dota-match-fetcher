# dota-match-fetcher

A GitHub Action that downloads the replays of Dota 2 matches played by the accounts in [`accounts.txt`](accounts.txt), analyzes them, and stores a summary of each match as JSON.

A match is included when **at least 2 of the tracked accounts** played in it and it is **not Turbo**.

## How it works

Runs daily at 02:48 UTC, which is 03:48 Stockholm time in winter and 04:48 in summer (and on demand from **Actions → Fetch and analyze matches → Run workflow**):

1. Finds the tracked accounts' matches since the start of the previous month using both [Stratz](https://stratz.com/api) and [OpenDota](https://docs.opendota.com/), combining their lists since each misses some matches.
2. Gets each replay's download link from OpenDota. If OpenDota doesn't have it yet, it asks OpenDota to look it up and checks again a few minutes later (or on the next run).
3. Downloads the `.dem` replay from Valve and reads it with [`extractor/`](extractor), a small Java program built on the [clarity](https://github.com/skadistats/clarity) replay parser. It records each hero's position, net worth, earned gold and last hits every second of the first 10 minutes.
4. [`scripts/analyze.py`](scripts/analyze.py) turns that into lanes, roles and each lane's net worth at 8:00, saved to `matches/<YYYY-MM>/<match_id>.json`. The replay itself is not kept.

Valve deletes replays after roughly two weeks, which is why it runs every day. Matches whose replay is already gone are listed in `state/unavailable.json` and not retried.

## What's in a match file

- `radiant_win`, `start_time`, `duration`, `tracked_account_ids`
- `players`: for each player their `account_id`, `team`, `hero`, `lane` (top/mid/bot), `role` (1-5), net worth, earned gold and last hits at 8:00
- `lanes`: for top, mid and bot, which players each side had there, their summed net worth at 8:00 and Radiant's lead (`radiant_lead`)
- `standard_lanes`: `false` when a team didn't play a normal 2-1-2 (trilane, jungler, etc.); roles are still assigned but are less certain

## Rules

- **Lane:** the lane the hero spent the most time in between 1:00 and 8:00 (time dead or in base is ignored).
- **Role:** safe lane core = 1, mid = 2, off lane core = 3, off lane support = 4, safe lane support = 5. The core is whoever had more last hits at 8:00. Radiant's safe lane is bot, Dire's is top.
  If a team didn't play a 2-1-2, its 3 players with the most last hits are the cores (mid = 2, safe lane = 1, the other = 3) and the other two are supports (off lane = 4, other = 5).
- **Lane winner:** compare the two sides' summed net worth in that lane at 8:00. Any lead wins the lane; only an exactly equal net worth is a draw.

These are constants at the top of `scripts/analyze.py` and easy to change, except the draw limit (`DRAW_MAX`), which is at the top of `scripts/monthly_report.py`. Lane winners aren't stored in the match files; the report works them out from `radiant_lead`, so changing the draw limit needs no re-processing.

## Setup

- `STRATZ_TOKEN` repository secret: a Stratz API token. Stratz allows a token to be used from only 2 IP addresses per 15 minutes, so running the workflow several times in quick succession can make Stratz refuse requests; OpenDota still finds the matches then.
- To change who is tracked, edit `accounts.txt` (one account ID per line).


## Monthly Discord report

At 10:48 UTC on the 1st of every month (11:48 Stockholm time in winter, 12:48 in summer), [`monthly-report.yml`](.github/workflows/monthly-report.yml) posts a lane report image for the previous month to Discord, and saves it to `reports/<YYYY-MM>.png`:

- **Header:** matches, the group's game win rate and lane win rate, and game win rate after winning / losing the lane.
- **Top laners:** each tracked player's best role (pos 1-5): the role with the highest lane win rate among those they played at least 15 lanes in. Ranked by that role's lane win rate (draws not counted), with its W-D-L, stomps and average lane net worth lead at 8:00 (NW@8); other roles don't count. The change vs. last month compares the same role.
- **Top lane partners:** the same for two tracked players sharing a lane.
- **Best duos:** game win rate of two tracked players on the same team.
- Changes vs. the month before in percentage points; "new" when there wasn't enough data that month.

It also saves one CSV per section with everyone, including those that don't meet the minimum lanes/games or win rate (not posted to Discord):

- `reports/<YYYY-MM>-laners.csv`: every tracked player, one row per role they played (`role`), with their best role marked in `best_role`.
- `reports/<YYYY-MM>-lane-partners.csv`: every pair of tracked players who shared a lane.
- `reports/<YYYY-MM>-duos.csv`: every pair of tracked players who played on the same team.

The ones in the image come first, in the same order, then everyone else by win rate (highest first; ties by most lanes/games), whether or not they meet the minimums. Columns:

- `rank`: position in the image; empty if not shown, with the reason in `not_shown_because` (e.g. "fewer than 15 lanes", "lane win rate under 51%", "pos 3 has a better win rate", "not in top 5").
- `lanes` or `games`, `wins`, `draws` (lanes only), `losses` and `win_rate` (lanes: draws not counted).
- Laners and lane partners: `stomps` and `avg_nw_lead_8` (NW@8); lane partners also `usual_lane`.
- `last_month_lanes` / `last_month_games` and `last_month_win_rate`: the month before, whatever the sample size (the image shows "new" below the minimum).

Names and avatars are the players' current Steam profiles (via OpenDota). The page is built as HTML and screenshotted with headless Chrome. Thresholds (minimum lanes/games, 51%+, stomp = lane won by 2,000+) are constants at the top of [`scripts/monthly_report.py`](scripts/monthly_report.py).

- Needs a `DISCORD_WEBHOOK_URL` repository secret (Discord channel → Edit Channel → Integrations → Webhooks → New Webhook → Copy Webhook URL).
- Run it by hand from **Actions → Monthly lane report → Run workflow**; pick a month, or untick "Post to Discord" to only save the image and CSVs.
- **Test monthly lane report** (manual only) posts to a test server instead, using the `DISCORD_WEBHOOK_URL_TEST` secret. It doesn't commit anything; the image and CSVs are attached to the run.
