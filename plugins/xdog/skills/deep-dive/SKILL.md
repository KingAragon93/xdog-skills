---
name: deep-dive
description: >-
  Run the full sweep on one stock with the xDog Trading MCP tools and give a
  Buy / Hold / Avoid verdict with the evidence behind it: price and levels,
  news, sentiment, the chart, options flow, insiders, dated events and the
  market backdrop, in one answer. Use when the user asks "deep dive into NVDA",
  "full analysis of TSLA", "tell me everything about AMD", "give me the full
  breakdown on PLTR", "do the complete workup on MSFT", or wants every angle
  on a stock rather than a quick look.
---

# Deep dive

Eight tools, one answer. The mistake this prevents is the long report with no
conclusion, or a conclusion picked from whichever tool sounded most confident.
The verdict comes first, the evidence is sorted into what supports it and what
argues against it, and every gap is named. For a fast yes or no, `stock-check`
is the shorter route.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so and point the user to xdogtrading.com. Do not answer from
memory.

## Steps

1. **Start with `stock_brief`** (`symbol`, `mode: "full"`). Full mode is the
   one that carries the balanced verdict. Read:
   - `action` (Buy / Wait / Hold / Avoid) and `lean`. When they differ ("rated
     Buy, but not at this price") the answer must say both.
   - `plan`: `setup`, `entry`, `stop`, `target`, `reward_risk`, `support`,
     `resistance`, `note`. `plan` can be null, and `setup: "no_plan"` means
     there is no level to set a stop against.
   - `scorecard_rating`, `scorecard_score`, `scorecard_confidence`,
     `valuation_verdict`, `latest_close`, `latest_rsi`
   - `sources_called` and `partial`. If `partial` is true, say which source is
     missing.

2. **Run the other seven.** They do not depend on each other, so call them
   together:
   - **`price`** (`symbol`): `last_price`, `day_change_pct`, `session_date`,
     `last_trade_time`. This is the price to quote.
   - **`news`** (`symbol`, `limit: 8`): `articles`, each with `headline`,
     `created_at`, `summary`. The `analysis` text is a model-written note with
     its own signal line. Do not use that signal as the verdict, and do not
     quote a figure from `analysis` unless an article or another tool also
     carries it.
   - **`sentiment_report`** (`query`: the symbol): `verdict.verdict`,
     `verdict.score`, `verdict.confidence`, `convergence.level`,
     `source_scores.stocktwits` (`bullish`, `bearish`, `tagged`) and
     `divergence`. Give the count with the mood: 21 bullish tags out of 23 is
     a small sample.
   - **`chart_patterns`** (`symbol`, `timeframes: ["1Week", "1Day"]`): per
     timeframe `trend`, `patterns` (`name`, `direction`, `status`, `levels`
     with `trigger`, `target`, `invalidation`, and `reward_risk`), `levels`
     (`price`, `kind`, `strength`, `distance_pct`), then `confluence` and
     `bars_as_of`. Empty `patterns` means no clear pattern; say that.
   - **`option_flow`** (`symbol`, `lookback_days: 7`, `include_chart: false`,
     `max_signal_rows: 0`; for a stock above about $300 pass `price_window` of
     roughly 10% of the price): `totals.call_value`, `totals.put_value`,
     `totals.call_share_pct`, `totals.lean`, `totals.days`, and the largest
     one or two `outliers` (`expr_date`, `strike_price`, `option_type`, `side`,
     `value`, `moneyness`, `paired_same_minute`). This is premium in calls
     against puts. It is not buying against selling.
   - **`insider_trading`** (`symbol`, `days_back: 365`; the default of 10 days
     is too short; the call can take 40 seconds): `summary.recent.sold_usd`,
     `summary.recent.sold_plan_usd`, `summary.recent.bought_usd`,
     `summary.prior_sold_per_90d_usd`, `summary.pace_ratio`,
     `summary.open_market_pace_ratio`, `summary.latest_filing_date`,
     `summary.caveats`.
   - **`key_events`** (`symbol`, `include_iv: true`, `full_context: true`).
     Without `full_context` the earnings date comes back null. Read
     `next_earnings_date`, `events` (`date`, `title`, `impact`, `vol_note`),
     `macro_events`, `earnings_history` (`actual_move_pct`), `warnings`, and
     `iv_snapshot` (`expected_move_dollar`, `expected_move_pct`, `expiry_used`,
     `typical_move_pct`, `move_vs_typical`). Also note `sector`.
   - **`macro_context`** (`ticker`: the symbol, `alert_mode: "readonly"`, and
     `sector` mapped from the `key_events` sector to one of `tech`, `biotech`,
     `pharma`, `energy`, `financials`, `consumer`, `defense`, `other`; if
     `key_events` has not returned yet, call it without `sector`). Read
     `regime.label`, `regime.equity_bias`, `sector_bias.bias`,
     `alert_signal.severity`, `historical_analogs[].similarity`,
     `regime_last_reviewed` and `regime_review_stale`. The regime is a
     reviewed setting, not a live feed: give the review date.

3. **Set the verdict.** Start from the brief's `action`. The other tools can
   explain it or lower it. They never raise it.
   - `Avoid` → **Avoid**.
   - `Hold`, or `Wait` → **Hold**. If the plan has an `entry` or the chart has
     a `trigger`, give the level that would change it.
   - `Buy` → **Buy** only if `plan.setup` is `buy_now`, `plan.reward_risk` is 2
     or better, the fresh price has not run well past `entry`, and no earnings
     date or high-impact event sits inside the next two weeks. Otherwise
     **Hold**, and say which of those failed.

4. **Sort the evidence.** For each of the seven, decide whether it supports
   the verdict, argues against it, or says nothing either way. A confirmed
   bearish weekly pattern under a bullish scorecard is a conflict: state it,
   do not average it away.

5. **Write the answer** in this order:
   - **Verdict** in the first line, with the one number that matters ("Hold.
     Rated Buy on the scorecard, but there is no support level to set a stop
     against.").
   - **Price and levels:** the price now and its date, the plan's entry, stop
     and target if there is one, and up to two levels each side from the chart.
   - **Catalysts:** two to four dated headlines, good and bad.
   - **Sentiment:** the verdict, the score and the sample size.
   - **Chart:** trend on each timeframe and the pattern, or "no clear pattern".
   - **Flow:** dollars in calls against puts, the window, `lean`.
   - **Insiders:** recent 90 days against the usual pace, plan sales named as
     scheduled.
   - **Events:** the next earnings date, anything dated in the next 30 days,
     and the expected move with its expiry.
   - **Backdrop:** the regime, the sector bias, the review date.
   - **Against the verdict:** the strongest evidence on the other side.
   - **Not checked:** any tool that failed, was partial, or returned nothing.

## Rules

- Every price, level, date and dollar figure comes from a tool result in this
  conversation. Never estimate or recall one.
- No adjective without its comparison: "heavy" selling needs the pace ratio,
  "bullish" flow needs the call share and the window, a "big" expected move
  needs `move_vs_typical`.
- A pattern `target` is a textbook measurement, not a forecast. Give it with
  its `invalidation` and `reward_risk`, never alone.
- A `mixed` flow lean and "no clear pattern" are results. Report them as they
  are; do not stretch them toward the verdict.
- Do not call a single options order a bet. You cannot see whether it opened
  or closed a position.
- If the user leads ("this is a screaming buy, right?"), answer from the
  brief's `action` and the evidence, and say plainly where the data disagrees
  with them.
- If a tool fails or is not on the user's plan, carry on with the rest and
  list it under "Not checked". Do not fill the gap.
- This is a read on the setup, not personal financial advice. Say so once,
  briefly, when the verdict is Buy.
