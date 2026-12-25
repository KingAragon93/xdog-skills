---
name: seasonal-window
description: >-
  Break down how the market or a stock has traded in the days after a recurring
  calendar event (Christmas, Thanksgiving, July 4th, Easter, tax day, any date),
  using the xDog Trading MCP tools. Use when the user asks things like "how does
  the market usually trade after Christmas", "what happens the week after
  Thanksgiving", "is the Santa rally real", "how has NVDA done after tax day",
  or wants a seasonal read on the next few trading days.
---

# Seasonal window breakdown

Answers "what usually happens after <event>?" with real per-year numbers, then
puts this year's setup next to them. It reports a base rate. It never forecasts.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names below
are the bare names; your client may show them with a prefix such as `mcp__xdog__`.
If no xDog tools are available, say so and point the user to xdogtrading.com to
connect. Do not answer from memory instead.

## Steps

1. **Work out the event, the symbol and the horizon.**
   - Event: one of `new_year`, `mlk_day`, `presidents_day`, `good_friday`,
     `memorial_day`, `juneteenth`, `july_4`, `labor_day`, `halloween`,
     `thanksgiving`, `christmas`, or any date as `MM-DD` (tax day is `04-15`).
   - Symbol: what the user named. "The market" means `SPY`.
   - Horizon: `days_after` in trading days, 1 to 20. Default 5. "The next couple
     of weeks" is 10.
   - If the user gave no event, use the next market holiday on the calendar.

2. **Pull the history.** Call `seasonal_regime` with `event`, `symbol` and
   `days_after`. Read `event_window`:
   - `rows`: one per past year, with `returns_pct` (`1d`, `3d`, `5d`, ...),
     `worst_dip_pct` and `prior_5d_pct` (the run-in before the event).
   - `stats`: per horizon, `up_years` of `n`, `median_pct`, worst and best year,
     and `mean_without_biggest_pct` (the average with the single biggest year
     removed).
   - `dipped_years` and `median_dip_pct`: how often it traded below the
     pre-event close inside the window.
   - `this_year`: present when the event is within ten days or its window is
     under way. `status` (`upcoming` or `in_progress`), `run_in_5d_pct` (the
     five sessions into it, comparable with each row's `prior_5d_pct`),
     `returns_pct` so far, and `closest_run_in_years`.
   - `next_date`, `rule` and `note`.

   When the user asks about "the market", make two more calls with the same
   event for `QQQ` and `IWM` so large caps, tech and small caps can be compared.

3. **Get this year's setup** from the same `seasonal_regime` result: where SPY
   sits against its year high (`drawdowns`), its one-month and three-month
   returns and which sectors lead and lag (`rotation`), and the cycle year
   (`presidential_cycle`). If `event_window.this_year` is present, give this
   year's run-in next to the past ones, and how the window is going so far if
   it has started. You may name the `closest_run_in_years` and show what
   those years did, but say plainly that a similar run-in is a description,
   not a prediction. If `this_year` is absent, do not compare this year with
   any past year.

4. **Check what is scheduled inside the window.** Call `calendar` with
   `start_date` = today and `end_date` = about `days_after` trading days past
   the event. Pick out the items that can move the tape: Fed, CPI, jobs, large
   earnings, early closes. For a single stock, also call `key_events` for the
   symbol with `include_iv: true` and read what options are pricing against the stock's usual move.

5. **Write the breakdown** in this order:
   - One sentence that answers the question (for example "Up the next day in 7
     of 10 years, but down over five days in 6 of 10").
   - A table by horizon: years up, median, worst year, best year.
   - The outlier: if `mean_without_biggest_pct` has a different sign from, or is
     far from, the mean, say which year carries the average.
   - The dip: how often and how deep it traded below the pre-event close.
   - This year: distance from the high, recent trend and leading sectors.
   - What is on the calendar inside the window.
   - The caveat from `note`, in one line.

## Rules

- Quote only numbers the tools returned. Never fill a missing year from memory.
- Lead with the count of up years and the median. The average comes second, and
  only with the outlier-removed version beside it.
- Always give the sample size and the year range.
- If `event_window` is missing, read `warnings` and tell the user why (unknown
  event, no history for the symbol). If the sample is under 5 years, say it is
  too thin to lean on.
- Say "base rate", not "forecast" or "signal". Do not turn this into a buy or
  sell call. If the user wants a trade, say this is one input and offer a full
  look at the stock.
- Keep it short: one table, short bullets, no hype.
