---
name: find-setups
description: >-
  Scan the market for stocks worth a closer look today with the xDog Trading
  MCP tools, then check the best few. Use when the user asks "what's moving
  today", "find me a trade", "any good setups", "what should I look at",
  "what sectors are hot", "scan the market", or wants ideas rather than a read
  on one named stock.
---

# Find setups

A scan produces candidates, not trades. This skill narrows a market scan to a
few names, checks each one, and is willing to say that nothing qualifies.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not list movers from memory.

## Steps

1. **Scan.** Call `market_scan` (defaults are fine). Read:
   - `hottest_sectors`: `sector`, `etf`, `change_pct`
   - `focus`: active names inside the hot sectors, with `day_change_pct` and
     `rel_volume_prev_day`
   - `active_movers`: the rest of the most-active list
   - `laggards`: names in a hot sector that have not moved with it
   - `enriched`: a short read on the top few (`verdict`, `latest_rsi`,
     `summary`)
   - `scanned`, `partial`, `generated_at`

   If the user wants chart setups specifically and the `pattern_scan` tool is
   available, call it too (`min_reward_risk: 2`) and read `hits`: `symbol`,
   `pattern`, `status`, `trigger`, `target`, `invalidation`, `reward_risk`,
   `volume_confirms`.

2. **Shortlist at most three.** Prefer, in this order:
   - a name in `focus` with volume clearly above the day before
     (`rel_volume_prev_day` 1.5 or more) that is not already up more than
     about 8% on the day
   - a `laggard` in a sector that is moving, with its `note`
   - a `pattern_scan` hit that is `confirmed` with `reward_risk` 2 or more

   Leave out a stock that is already far extended on the day. Chasing it is
   the most common way a scan loses money.

3. **Check each one.** Call `stock_brief` (`mode: "core"`) and read `action`,
   `plan` (`setup`, `entry`, `stop`, `target`, `reward_risk`) and `pattern`.
   Keep a name only if the plan has an entry and stop and the reward-to-risk
   is 2 or better. Call `key_events` and drop or flag anything with earnings
   inside two weeks.

4. **Write the answer:**
   - The backdrop in one line: which sectors lead and by how much.
   - For each name that survived: the price, why it came up, the entry, stop
     and target, the reward-to-risk, and what would cancel it.
   - Names that came up but did not pass, in one line each, with the reason
     ("up 14% already", "reward-to-risk 1.2", "earnings Thursday").
   - If nothing passed, say "Nothing qualifies today" and stop. That is a
     complete answer.

## Rules

- Being on the list is not a reason to buy. Every name needs the step 3
  check before it is presented as a setup.
- Never present more than three. A long list is a watchlist, not an answer.
- Every price and level comes from a tool result. Outside market hours, say
  the scan reflects the last session and give `generated_at`.
- If `partial` is true, say the scan was incomplete.
- Low-priced, thinly traded movers can gap and halt. If one is on the
  shortlist, say so next to it.
- This is a list of things to look at, not personal financial advice. Say so
  once.
