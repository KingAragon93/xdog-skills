---
name: dark-pool-read
description: >-
  Read a stock's dark pool and off-exchange volume with the xDog Trading MCP
  tools and say whether it is unusual for that stock. Use when the user asks
  "what's the dark pool activity on NVDA", "is there dark pool buying", "how
  much of AAPL traded off exchange", "is the short volume high on TSLA", or
  pastes a claim about dark pool prints or short volume.
---

# Dark pool read

Off-exchange volume is the most over-claimed number in retail trading. This
data shows **how much** traded away from the exchanges. It never shows who
bought, who sold, or at what price.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not quote dark pool figures from memory.

## Steps

1. **Call `dark_pool`** with the symbol. Use `lookback_days: 10` when the user
   asks about a trend; the default returns five days.

2. **Read the result:**
   - `as_of_date`: the trading day the top row describes
   - `days`: per day, `dark_pool_pct` (share of that day's volume that traded
     off exchange), `off_exchange_volume`, `consolidated_volume`,
     `short_ratio`
   - `baseline`: `avg_dark_pool_pct_20d`, `std_dark_pool_pct_20d`,
     `avg_short_ratio_20d`, `avg_off_exchange_volume_20d`, `sample_days`
   - `signal`: `elevated`, `normal`, `low` or `insufficient_data`
   - `deviation_pp` (points above or below the 20-day average) and `zscore`
   - `volume_elevation`: the day's off-exchange shares divided by their own
     20-day average
   - `backed_by_volume`: set only when the signal is `elevated`. `false` means
     the share is high only because total volume was thin.
   - `venues` and `notes`

3. **Check the share against the volume.** This is the step that prevents the
   usual mistake. `dark_pool_pct` is a ratio, so it rises when total volume
   falls:
   - `signal: elevated` and `backed_by_volume: true` → more shares than usual
     really did trade off exchange. Say how much (`volume_elevation`); it is
     only clearly above normal from about 1.3.
   - `signal: elevated` and `backed_by_volume: false` → the share is high
     only because the whole day was quiet (a half day, a holiday week). Say
     that plainly. It is not accumulation.
   - `normal` or `low` → say so. That is the usual answer.
   - `insufficient_data` → say there is not enough history to judge.

4. **Short volume.** `short_ratio` is the share of off-exchange volume marked
   short. Most of it is market makers filling ordinary buy orders, so the raw
   level (often 40% to 60%) means nothing by itself. Compare it with
   `avg_short_ratio_20d` and mention it only if it is well away from that
   average. It is not short interest and it does not count bearish bets.

5. **Venues, only if asked.** `venues` describes a week two to four weeks
   back (`week_start`). It names the venues that handled the stock, not who
   was trading. Give the date with it.

6. **Write the answer:**
   - One sentence: normal, or elevated and whether real volume backs it.
   - The day's share against the 20-day average, and the volume comparison.
   - The trend across the returned days, if there is one.
   - One line on what this data cannot show.

## Rules

- Never say "dark pool buying", "accumulation", "institutions are loading" or
  "smart money". The data has no direction.
- Never describe single block trades. This is one end-of-day total per stock.
- Always give `as_of_date`. The data is published in the evening, so before
  then the newest row is the prior session.
- Read the deviation from the stock's own baseline, not the raw percentage. A
  45% share is high for one stock and ordinary for another.
- If `partial` is true or `dark_pool_pct` is missing, say which part is
  missing.
