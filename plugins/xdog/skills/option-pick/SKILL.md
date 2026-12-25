---
name: option-pick
description: >-
  Pick an options contract for a stock idea with the xDog Trading MCP tools and
  say plainly what it costs and what has to happen for it to pay. Use when the
  user asks "which option should I buy on NVDA", "best call for a TSLA swing",
  "what strike and expiry", "calls or shares", "is this contract a good one",
  or has a directional view and wants to express it with options.
---

# Option pick

Chooses a contract for a view the user already holds. It does not supply the
view: if they have not decided on a direction, run `stock-check` first.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Never quote an option price from memory.

## Steps

1. **Pin down the view.** You need the direction (up or down) and how long
   the user expects the move to take. If either is missing, ask once. Map the
   time frame to `duration`:
   - days to two weeks → `short` (3 to 14 days to expiry)
   - a few weeks to two months → `medium` (21 to 60 days)
   - longer → `long` (60 to 180 days)

2. **Call `optimal_option`** with `symbol`, `direction` (`call` or `put`) and
   `duration`. Do not use `direction: auto` when the user has stated a view.
   Read `spot`, `play_desc`, `best` and `alternatives`. Each contract has:
   - `expiry`, `dte`, `strike`, `type`
   - `bid`, `ask`, `mid`, `spread_pct`, `volume`
   - `delta`, `iv`, `leverage`
   - `breakeven`, `be_move_pct`, `cost_per_contract`

   If `ok` is false or `best` is null, report `error` and stop. Do not build a
   contract yourself.

3. **Check the move it needs against what is priced.** Call `key_events` with
   `include_iv: true`. From `iv_snapshot` read `expected_move_pct`,
   `expiry_used` and `move_vs_typical`; from the events, anything dated before
   the contract's expiry.
   - `be_move_pct` above the priced move for a similar window → the stock has
     to do more than the market expects just to break even. Say so.
   - Earnings before expiry → the price of the option includes the event, and
     it usually drops right after, even when the stock moves the right way.
   - `move_vs_typical` 1.3 or higher → options are dear right now.

4. **Check it can be traded.** `spread_pct` above about 10, or `volume` under
   about 100, means a poor fill: you lose part of the spread getting in and
   again getting out. Prefer an alternative with a tighter spread, and say
   why you switched.

5. **Write the answer:**
   - The contract in one line: "NVDA Jan 15 $145 call, about $4.20, $420 per
     contract."
   - **What it needs:** the breakeven price and the percent move to get
     there, by the expiry date.
   - **What you can lose:** the full `cost_per_contract`, if the stock is
     below (calls) or above (puts) the strike at expiry.
   - How that move compares with what options are pricing.
   - Anything dated before expiry.
   - One alternative, and what it trades off (cheaper but needs a bigger
     move, or dearer but moves more like the stock).

## Rules

- Every price, delta and breakeven comes from the tool. Quote the mid, and say
  it is a mid: the real fill will be between it and the ask.
- Always give the maximum loss in dollars per contract.
- Do not suggest a number of contracts or a share of the account.
- Do not recommend selling options, spreads or anything with more than the
  premium at risk. This skill covers buying one call or one put.
- Outside market hours the quotes are from the last session and may be stale
  or wide. Say so.
- If the user asked "calls or shares": shares have no expiry and no time decay.
  An option costs less up front, but it can lose everything while the stock
  is merely flat. Say that in one sentence; do not pick for them.
- This is not personal financial advice. Say so once.
