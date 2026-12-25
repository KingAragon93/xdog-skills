---
name: expected-move
description: >-
  Explain how big a move the options market is pricing for a stock and whether
  that is more or less than the stock normally moves, using the xDog Trading MCP
  tools. Use when the user asks "what move is priced in", "how much could NVDA
  move by earnings", "are options expensive on TSLA", "is the market braced for
  a big move", "what's the implied move", or is weighing an options trade around
  an event.
---

# Expected move

Says what options are pricing, in plain numbers, and puts it next to what the
stock actually does. The common mistake this skill exists to prevent: quoting a
percentage as if it were alarming when it is that stock's ordinary month.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not quote an implied move from memory.

## Steps

1. Call `key_events` for the symbol with `include_iv: true`. It is off by
   default, and without it there is no `iv_snapshot`. Read `iv_snapshot`:
   - `stock_price`, `atm_strike`, `straddle_cost`
   - `expiry_used`, `days_to_expiry`
   - `expected_move_pct`, `expected_move_dollar`
   - `typical_move_pct`: the stock's average absolute move over the same number
     of trading days across the past year
   - `move_vs_typical`: the ratio of the two
   - `note`

   Also read the dated events between today and `expiry_used` (earnings, Fed,
   product events).

2. **Translate the move into a range**: price minus and plus
   `expected_move_dollar`, by `expiry_used`. Say that this is roughly a
   two-in-three range, not a limit.

3. **Compare with normal** using `move_vs_typical`:
   - 1.3 or higher → options are pricing clearly more than usual. Say how much
     ("about one and a half times its usual swing").
   - between 0.75 and 1.3 → about in line with usual. Say exactly that. This is
     the most common result and it is a real answer.
   - 0.75 or lower → a calmer stretch than usual is priced.
   - missing → say there was not enough price history to compare, and give the
     move without a judgement.

4. **Connect it to the calendar.** If earnings or another dated event falls
   before `expiry_used`, say the priced move includes it. If nothing is
   scheduled and the ratio is high, say the market is pricing something the
   calendar does not show.

5. **If the user is weighing an options trade**, add what the number means for
   them: a buyer of calls or puts needs the stock to move more than the priced
   move to profit at expiry; a high ratio makes options dear, a low one makes
   them cheap. For choosing a contract, hand off to `optimal_option`.

## Answer shape

- One sentence: the move, the window, and the comparison ("Options price about
  ±9% over the next 22 days, roughly in line with what NVDA usually does.").
- The range in dollars.
- What is on the calendar inside the window.
- One line on what it means for an options buyer, if relevant.

## Rules

- Never describe a move as big, elevated, or "braced for" without
  `move_vs_typical` backing it.
- Quote the expiry and day count with every percentage. A 9% move over 22 days
  and over 3 days are different claims.
- The priced move has no direction. Do not read it as bullish or bearish.
