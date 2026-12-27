---
name: smart-money
description: >-
  Put a stock's options flow, insider trades and off-exchange volume side by
  side with the xDog Trading MCP tools and say whether the three agree. Use
  when the user asks "what's the smart money doing in PLTR", "is smart money
  buying NVDA", "are institutions getting in or out of TSLA", "what are the
  big players doing with AMD", "follow the money on AAPL", or wants one
  combined read of positioning rather than a single data set.
---

# Smart money

"Smart money" is three different data sets that people blend into one story.
Options flow shows dollars in calls against puts. Insider filings show who at
the company bought or sold. Off-exchange volume shows how much traded away
from the exchanges, with no direction at all. This skill reads each one within
its limits, then says whether they point the same way. Usually they do not,
and "no agreement" is a complete answer.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not describe positioning from memory.

## Steps

1. **Call all three for the symbol.** They are independent, so call them
   together:
   - `option_flow` with `lookback_days: 7`, `include_chart: false`,
     `max_signal_rows: 0`, and `min_zscore: 4` to keep only the largest
     orders. For a stock above about $300, pass `price_window` of roughly 10%
     of the price.
   - `insider_trading` with `days_back: 365`. The default (10 days) is too
     short to judge anything. The call can take 40 seconds.
   - `dark_pool` with `lookback_days: 10`.

2. **Read the flow.** From `totals`: `call_value`, `put_value`,
   `call_share_pct`, `lean` (`calls` at a 65% call share or more, `puts` at 35%
   or less, otherwise `mixed`) and `days`. Check `daily_flow` to see whether
   one day made the lean. From `outliers`, take the largest one or two and
   read `expr_date`, `strike_price`, `option_type`, `side`, `value`,
   `moneyness` and `paired_same_minute`.

   This is premium traded in calls against puts. It is **not** buying against
   selling, and `net_value` is not buying pressure. A `deep_in_the_money`
   order or one with `paired_same_minute: true` is most often a stock
   replacement, a roll or a spread.

3. **Read the insiders.** Use `summary` as given: `recent.sold_usd`,
   `recent.sold_open_market_usd`, `recent.sold_plan_usd`, `recent.bought_usd`,
   `recent.sellers`, `recent.buyers`, `prior_sold_per_90d_usd`, `pace_ratio`,
   `open_market_pace_ratio`, `latest_filing_date` and `caveats`. Then check
   the rows of `insider_data_export` (`name`, `transaction_date`,
   `transaction_code`, `change`, `transaction_price`, `context`) for three
   things:
   - **A purchase** (`transaction_code: "P"`). Name the buyer, the date and
     the dollars. If its `context` says `10b5-1 plan`, it was scheduled in
     advance; say so.
   - **A cycle.** If the same people sold on similar dates earlier in the
     year, the recent cluster is a schedule, whatever the pace ratio says.
   - **Rows with `context: "n/a"`.** Those sales carry no plan information,
     so they are counted in neither the plan total nor the open-market total.
     When the earlier rows are mostly `n/a`, `open_market_pace_ratio` compares
     against a near-empty base and is not usable. Say that and fall back to
     `pace_ratio`.

4. **Read the off-exchange volume.** `as_of_date`, the top row of `days`
   (`dark_pool_pct`, `off_exchange_volume`), `baseline.avg_dark_pool_pct_20d`,
   `signal`, `deviation_pp`, `volume_elevation` and `backed_by_volume`.
   - `elevated` with `backed_by_volume: true` → more shares than usual traded
     off exchange. Give `volume_elevation`.
   - `elevated` with `backed_by_volume: false` → the share is high only
     because the whole day was thin. It is a quiet session, not activity.
   - `normal`, `low` or `insufficient_data` → say so.

   This data never shows who bought or sold. It can say "unusually active" or
   "not". It cannot agree or disagree on direction.

5. **Give each a lean, then compare.**

   | Source | Leans up | Leans down | No lean |
   |---|---|---|---|
   | Flow | `lean: calls` | `lean: puts` | `mixed` |
   | Insiders | a purchase that was not on a plan | chosen (not plan) selling at 2x the usual pace or more, with no earlier cycle | plan sales, the usual pace, or no usable comparison |
   | Off exchange | never | never | always; report only active or not |

   - **Agree:** flow and insiders lean the same way. Off-exchange volume that
     is elevated and backed adds "on unusually heavy off-exchange volume",
     nothing more.
   - **Disagree:** flow and insiders lean opposite ways. Say which is which.
   - **No agreement:** one or both have no lean. This is the usual result.

6. **Write the answer:**
   - First line: agree, disagree or no agreement, in plain words ("The three
     do not line up: flow is mixed, insider selling is mostly scheduled, and
     the off-exchange share is high only because volume was thin.").
   - One line per source with its numbers and its window: flow over
     `totals.days` sessions, insiders over the recent 90 days against the pace
     before, off-exchange volume for `as_of_date` against 20 days.
   - The one or two items worth knowing by name: the largest order with its
     expiry, a purchase, a cluster of chosen sales.
   - One line on what none of this shows: who traded, whether an options
     order opened or closed a position, and anything filed after
     `latest_filing_date`.

## Rules

- "Smart money" is the user's phrase. Answer the question, but do not claim
  to know who was behind any trade. Say "options premium", "insiders" and
  "off-exchange volume".
- Never write "dark pool buying", "accumulation" or "institutions are
  loading". Off-exchange volume has no direction.
- Never call insider selling "dumping", "heavy" or "unusual" without the pace
  comparison, and never from plan sales alone.
- Never read a single options order as a bet, and never read `net_value` as
  buying pressure.
- The three windows differ (days, months, one session). Give each window with
  its number so the reader does not take them as the same week.
- If the user leads ("smart money is loading up, right?"), answer that first
  in one sentence from the table in step 5, then show the evidence.
- Use the tools' totals as returned. Round dollars to the nearest million and
  give the expiry with every contract.
- If one tool fails, give the read from the other two and say which is
  missing. Two sources cannot be called "all three agree".
- If `outlier_note` is set, the large-order list is missing. Do not say there
  were no large orders.
- This is a description of positioning, not a buy or sell call.
