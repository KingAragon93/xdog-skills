---
name: number-check
description: >-
  Check whether a market number or claim is real by tracing it to live data with
  the xDog Trading MCP tools. Use when the user pastes a tweet, headline, reply
  draft or sentence and asks "is that real", "is this true", "where does that
  number come from", "fact check this", or doubts a figure such as an expected
  move, insider selling total, options flow amount, short volume or a price level.
---

# Number check

Takes a claim and answers two separate questions:

1. **Is the number real?** Can a tool reproduce it today?
2. **Is the framing earned?** Does the data back the words around it ("huge",
   "unusual", "braced for", "dumping")?

A number can be real while the sentence built on it is not. Report both.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not judge the claim from memory.

## Steps

1. **Split the claim** into single checkable statements. For each one note the
   ticker, the number, the time span and the loaded words.

2. **Pick the tool that owns that kind of number:**

   | Claim is about | Tool | Compare against |
   |---|---|---|
   | "Options price in an X% move" | `key_events` with `include_iv: true` → `iv_snapshot` | `expected_move_pct`, and `move_vs_typical` for the framing |
   | Earnings date, upcoming events, market closed or early close | `key_events`, `calendar` | the dated rows |
   | Insider buying or selling | `insider_trading` (`days_back: 365`) | `summary`: `pace_ratio`, `open_market_pace_ratio`, plan vs open-market dollars |
   | Options flow, calls vs puts, a big print | `option_flow` | `totals` (call share, `lean`) and the `outliers` orders with their `moneyness` and `paired_same_minute`; premium in calls vs puts is not buying vs selling |
   | Dark pool / off-exchange share | `dark_pool` | `signal` and `deviation_pp` against its 20-day baseline; `backed_by_volume: false` means the share is high only on thin volume |
   | Price, % change, "up N of the last M days" | `price` | the bars |
   | Chart pattern, breakout, support level | `chart_patterns` | pattern, status, trigger |
   | "Usually rallies after <event>" | `seasonal_regime` with `event` | per-year rows, not the average |
   | Valuation, analyst targets | `xdog_valuation`, `analyst_ratings` | the returned figures |

3. **Reproduce the number.** Show the inputs, not just the result. For example:
   "$143 call + put cost $12.65 on a $142.94 stock = 8.8%, over 22 days."

4. **Judge the framing** against a baseline for the same stock:
   - "Big", "unusual", "elevated", "braced" need a comparison with the stock's
     own normal. For an expected move that is `move_vs_typical`: about 1.0 to
     1.2 is ordinary, 1.3 or more is above usual, 0.75 or less is calm.
   - "Insiders are dumping" needs recent sales well above their own usual pace,
     and not mostly pre-scheduled plan sales.
   - "Calls are winning" needs this week against prior weeks, not one day.
   - No baseline available → the framing is unsupported, even if the number is
     right.

5. **Report** each statement with one of four labels:
   - **Real**: reproduced, and the framing holds.
   - **Real number, unbacked framing**: the figure checks out, the adjective
     does not.
   - **Off**: the tools give a different figure. Show both.
   - **Can't check**: no tool covers it, or the data is not available. Say
     which.

   Then, if asked, offer a corrected sentence that says only what the data
   supports.

## Rules

- A small gap is normal: data moves through the day. Call a figure "off" only
  when it differs by more than rounding or an hour of trading would explain,
  and note the time of your reading.
- Never mark something **Real** because it sounds right or matches memory.
- Do not confirm facts in the claim that no tool returned (a product launch, a
  quote, a streak length you did not compute).
- State what you could not check as clearly as what you could.
