---
name: stock-check
description: >-
  Give a quick, honest read on one stock using the xDog Trading MCP tools: buy
  now, wait for a level, or leave it alone. Use when the user asks "what about
  NVDA", "is GS a buy here", "should I get into MA now", "check TSLA for me",
  "what about now" for a stock already discussed, or names a ticker and wants an
  opinion on entering it.
---

# Stock check

One stock, one clear answer: **buy now**, **wait for a price**, or **no trade**.
"Wait" and "no trade" are normal answers. Most checks should end there.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names below
are bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog
tools are available, say so and point the user to xdogtrading.com. Do not answer
from memory.

## Steps

1. **Start with `stock_brief`** (`symbol`, `mode: "core"`). Read:
   - `action` (Buy / Wait / Hold / Avoid) and `summary`
   - `plan`: `setup` (`buy_now`, `wait_pullback`, `wait_breakout`, `no_edge`,
     `no_plan`), `entry`, `stop`, `target`, `reward_risk`, `support`,
     `resistance`
   - `pattern`: `name`, `direction`, `status`, `trigger`, `invalidation`,
     `volume_confirms`
   - `latest_close`, `latest_rsi`

2. **Check the price is current.** Call `price` for the symbol. If it has moved
   more than about 1% from `latest_close`, use the fresh price when judging the
   distance to `entry`, `stop` and `target`.

3. **Look for a reason not to.** Call `key_events` for the symbol with
   `include_iv: true`. Flag earnings
   or another dated event inside the next two weeks: the plan's stop does not
   protect against a gap.

4. **Only when the brief says Buy, or the user is about to put money in**, add:
   - `option_flow` (`lookback_days: 7`) for where options money sat this week
   - `insider_trading` (`days_back: 365`) for selling in the last 90 days
     against the rest of the year
   Skip these for a plain "Wait" or "Avoid". They cost calls and will not
   change the answer.

5. **Decide**, using these rules in order:
   - `no_edge`, `no_plan` or `action: Avoid` → **no trade**. Say why in one line.
   - Reward-to-risk below 2 → **no trade at this price**. Give the price where
     it would reach 2.
   - Price is already well above `entry` (the move has happened) → **wait**.
     Do not chase. Give the pullback level.
   - `wait_pullback` or `wait_breakout` → **wait**, with the exact level and
     what has to happen there (a close above, a hold of support).
   - `buy_now`, reward-to-risk 2 or better, no event in the way → **buy now**,
     with entry, stop and target.

6. **Write the answer:**
   - First line: the verdict and the one number that matters ("Wait. It needs a
     close above $859.20.").
   - Price now, and how far it is from the entry, stop and target.
   - The chart read in one sentence, if `pattern` is present.
   - Anything dated in the way (earnings, a Fed day).
   - Flow and insiders in one line each, only if step 4 ran.
   - What would change the answer.

## Rules

- Every price and level comes from a tool result in this conversation. Never
  estimate or recall one.
- If two tools disagree (brief says Buy, pattern is bearish), say so plainly.
  Do not pick the one that fits the user's hope.
- If a tool fails or is not on the user's plan, say which part of the check is
  missing. Do not fill the gap.
- A follow-up like "what about now?" means: re-run `price` and compare with the
  levels already given. Re-run `stock_brief` only if the price crossed one.
- This is a read on the setup, not personal financial advice. Say so once,
  briefly, when the verdict is buy.
