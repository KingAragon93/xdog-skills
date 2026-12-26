---
name: flow-read
description: >-
  Read a stock's options flow with the xDog Trading MCP tools: where the money
  went this week, calls against puts, and the largest single orders, without
  over-reading them. Use when the user asks "what's the options flow on NVDA",
  "any unusual options activity", "are people buying calls on TSLA", "who is
  betting on AAPL", "what was that big options print", or pastes a claim about
  a large options trade.
---

# Flow read

Options flow is easy to over-read. A large order can be a hedge, a roll, or
one leg of a spread. This skill reports what the data shows and stops there.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not describe flow from memory.

## Steps

1. **Call `option_flow`** with the symbol and:
   - `lookback_days: 7` (use 30 if the user asks about a trend)
   - `include_chart: false` unless the user asked for the chart
   - `max_signal_rows: 0` (the daily totals and the outliers are enough)
   - `min_zscore`: how far from normal an order must be to appear in
     `outliers`. The default is 2. Raise it (4 to 6) on a heavily traded name
     to keep only the largest orders.
   - `price_window`: the default covers strikes within $25 of the price. For a
     stock above about $300, pass roughly 10% of the price so the read is not
     cut off.

2. **Read `totals`**: `call_value` and `put_value` (dollars of premium over
   the window), `call_share_pct`, `lean` (`calls` at a 65% call share or more,
   `puts` at 35% or less, otherwise `mixed`), `most_call_heavy_day`,
   `most_put_heavy_day`. Use these as given.

   This is premium traded in calls against puts. It is **not** buying against
   selling, and `net_value` in `daily_flow` is not buying pressure either.

3. **Describe the lean** using `lean` and the share. `mixed` is a real answer:
   say mixed. Then read `daily_flow` (one row per day) to see whether the lean
   was steady or came from one day. One lopsided day inside a mixed week is
   one day, not a trend. Say which day.

4. **Read `outliers`**, the orders far above this stock's own normal size.
   Each has `market_time_r`, `symbol` (the contract), `strike_price`,
   `expr_date`, `option_type` (`call` or `put`), `C` or `P` (contracts), `p`
   (price per contract), `side` (`BOUGHT` or `SOLD`), `value`, `close` (the
   stock price), `moneyness` and `paired_same_minute`.

   For the largest two or three, check before describing them:
   - **`moneyness: deep_in_the_money`.** The order behaves like the stock
     itself and is often a stock replacement, a roll or a hedge. It is not a
     bet on a big move.
   - **`paired_same_minute: true`.** An order on the other side printed in
     the same minute. Find its partner in the list (same time, similar size)
     and report the two as one trade: a roll or a spread.
   - **Side.** `BOUGHT` and `SOLD` are the tool's read of each order. A call
     that was sold is not a bullish bet. Say what the seller or buyer gains
     and where ("collects the premium if the stock stays above $330"), and
     leave it there. Do not label a single order bullish or bearish.

5. **Write the answer:**
   - One sentence on the lean, with the dollars and the window ("About $145M
     in calls against $89M in puts over four sessions, a 62% call share:
     mixed, leaning calls.").
   - The day that stood out, if one did.
   - The largest orders, each in one plain line: time, contract, size, side,
     and what kind of trade it most likely is.
   - One line on what it does not show.

## Rules

- If the user asks "are people betting on a rally" (or a drop), answer that
  question first in one sentence, from the call share and the days, then show
  the evidence.
- Never write that someone "bet" on a direction from a single order. You
  cannot see whether it opened or closed a position, or what stock they hold
  against it. Write what traded.
- Never read `net_value` as buying pressure.
- "Unusual" needs a comparison. The `outliers` list is that comparison for
  single orders (unusual for this stock). For the week as a whole, compare
  with a longer window (`lookback_days: 30`) before calling it unusual.
- Quote dollar amounts as returned and rounded to the nearest million. Give
  the expiry with every contract.
- If `daily_flow` is empty or the call fails, say the flow could not be read.
  Retry once with a smaller `lookback_days` before giving up.
- If `outlier_note` is set, the single-order scan did not finish. Say the
  totals are complete and the big-order list is missing. Do not say there
  were no big orders.
- Flow is one input. Do not turn it into a buy or sell call.
