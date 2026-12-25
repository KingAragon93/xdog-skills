---
name: week-ahead
description: >-
  Build a short briefing on the trading week ahead with the xDog Trading MCP
  tools: the scheduled events that can move the market, the big earnings, what
  the user's own stocks have coming, and the market backdrop. Use when the user
  asks "what's coming up this week", "what should I watch next week", "week
  ahead", "anything big on the calendar", "prep me for Monday", or wants a
  Sunday-night or Monday-morning rundown.
---

# Week ahead

A dated list of what is scheduled, plus the backdrop. It prepares the user for
the week. It does not predict it.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not list events from memory: dates move.

## Steps

1. **Set the window.** On a weekday before the close, it is today through
   Friday. On a Friday evening or a weekend, it is next Monday through Friday.
   State the dates you used.

2. **Pull the calendar.** Call `calendar` with `start_date` and `end_date` for
   the window and no symbol. Read `events`:
   - `event_type: "economic"`: `event_name`, `date`, `importance`
   - `event_type: "earnings"`: `symbol`, `date`, `consensus_eps`,
     `consensus_revenue`
   - `event_type: "market"`: days the market is closed (`importance:
     "closed"`) or closes early at 1 PM ET (`"early_close"`)
   - `earnings_in_window` (the full count; the rows are the largest by
     revenue) and `notes`

   The data has no before-open or after-close times. Do not add them.

3. **Find the user's stocks.** Use the tickers they named. If they named none,
   call `watchlist` with `action: "show"` and use their saved list. If that is
   empty too, skip this step and say the briefing is market-wide only.

   For each stock (at most eight, to keep it quick), call `key_events` with
   `include_iv: true` and `days_ahead: 10`. Keep only what falls inside the
   window: earnings, dated company events, and from `iv_snapshot` the
   `expected_move_pct` with `move_vs_typical`. Recent headlines are not part
   of a week-ahead list. Mention at most two per stock, and only when options
   are pricing more than usual (`move_vs_typical` 1.3 or higher) with nothing
   dated to explain it. Label them as last week's news.

4. **Get the backdrop.** Call `seasonal_regime`. Read where SPY sits against
   its high (`drawdowns`), which sectors lead and lag (`rotation`), and the
   seasonal base rate for this part of the year. If a market holiday falls in
   or just before the window, call it again with that `event` (for example
   `christmas`, `thanksgiving`, `july_4`) and read `event_window.stats` and
   `event_window.this_year` (this year's run-in, and progress so far if the
   holiday has passed).

5. **Write the briefing**, in this order:
   - **The one thing.** The single event most likely to move the market this
     week, and its day. If nothing stands out, say it is a quiet calendar.
   - **Day by day.** Monday to Friday, one line each: economic releases first,
     then the largest earnings. Leave a day out if nothing is scheduled.
     Mark closed days and early closes from the `market` rows. A week with
     one is a short week: say so in "The one thing" if nothing bigger is on.
   - **Your stocks.** Only the ones with something inside the window: the
     event, the date, and the move options are pricing against that stock's
     usual move.
   - **Backdrop.** Two lines: where the market is against its high and what
     is leading, then the seasonal base rate with its sample size.

## Rules

- Every date comes from a tool result. If `calendar` did not return an event,
  it is not in the briefing, even if you expect it (a Fed meeting, a jobs
  report).
- List what is scheduled. Do not say what a release "will" show or how the
  market "should" react.
- Give earnings as "reports Tuesday", never with a session time.
- Name at most three reporting companies per day. If the largest of the week
  has consensus revenue under about $1 billion, say "no large companies
  report" in one line and do not list the small ones.
- The seasonal line is a base rate. Lead with the count of up years and the
  median, and give the sample size.
- If a call fails, name the missing section. Do not fill it.
- Keep it to one screen. Fewer than about twelve lines for the day-by-day.
