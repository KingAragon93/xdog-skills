---
name: trade-check
description: >-
  Check a trade the user has already planned (ticker, long or short, entry,
  stop, target) with the xDog Trading MCP tools: work out the reward to risk
  from their own numbers, confirm the price, look for a dated event inside the
  hold, and get a second opinion on the plan. Use when the user asks "walk me
  through whether to take this trade", "should I take this trade", "check my
  trade plan", "long AMD at 480, stop 462, target 520, thoughts?", "is my stop
  too tight", "what's my risk reward on this", or describes an entry, stop and
  target and wants it reviewed.
---

# Trade check

The user brings the plan; this skill tests it. The mistake it prevents is
answering "is this a good trade" with an opinion on the stock. A good stock
with a stop in the wrong place, a target too close, or earnings in the middle
of the hold is still a bad plan. A plan with no stop is not a plan yet, and
the answer says so.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. The arithmetic in step 2 still works without them; the
price, the events and the second opinion do not, so do not supply those from
memory.

## Steps

1. **Write down the plan as given:** ticker, direction (long or short), entry,
   stop, target, and how long they mean to hold. Use the user's numbers
   exactly.
   - If the stop or the target is missing, the plan is **incomplete**. Say
     which piece is missing in the first line. Do not pick the level for them.
     Still run steps 3 and 4 and say what the missing number has to be for the
     reward to risk to reach 2.
   - If the direction is not stated, infer it only when the numbers allow one
     reading (stop below entry and target above is a long). Otherwise ask.
   - If the hold is not stated, say you are assuming a swing of days to a few
     weeks.

2. **Do the arithmetic** from their numbers, before any tool call:
   - Long: risk = entry − stop, reward = target − entry.
   - Short: risk = stop − entry, reward = entry − target.
   - Reward to risk = reward ÷ risk, to one decimal. Give risk and reward per
     share in dollars and as a percent of the entry.
   - **Check the order of the levels.** A long needs stop < entry < target. A
     short needs target < entry < stop. If the levels are the wrong way round,
     say so, give no ratio, and ask whether the direction or a number is
     mistyped.
   - Below 2: give the target that would make it 2 (long: entry + 2 × risk;
     short: entry − 2 × risk), or the stop that would.

3. **Confirm the price.** Call `price` with the symbol. Read `last_price`,
   `last_trade_time`, `session_date`, `day_change_pct`, and `extended_session`
   with `extended_change_pct` when present.
   - Give the distance from `last_price` to the entry in percent.
   - If the price is already past the entry toward the target, redo the ratio
     from `last_price`: that is the trade actually on offer now.
   - If the price is already through the stop, the plan is void as written.
   - If `session_date` is not today, say the price is from that session.

4. **Look for a dated event inside the hold.** Call `key_events` with the
   symbol, `include_iv: true` and `full_context: true` (without it the
   earnings date comes back null). Set `days_ahead` to cover the hold; the
   default is 30. Read:
   - `next_earnings_date`, and `earnings_history[].actual_move_pct` for how
     far the stock moved on the last four reports
   - `events` and `macro_events` with a `date` inside the hold (`title`,
     `impact`, `vol_note`), and `warnings`
   - `iv_snapshot`: `expected_move_dollar`, `expected_move_pct`, `expiry_used`,
     `days_to_expiry`, `move_vs_typical`

   Earnings inside the hold: a stop does not protect against an overnight
   gap. Say that, with the date. Then compare the stop distance from step 2
   with `expected_move_dollar`. A stop well inside the expected move can be
   hit by ordinary movement; say so, and give the expiry the move is measured
   to, since it may be longer than the hold. Quote the move as returned. Do
   not rescale it to the length of the hold.

5. **Get the second opinion.** Call `trade_helper` with:
   - `prompt`: the plan in one or two sentences, with the direction, the three
     prices and the hold, ending in a question ("Is this plan sound, and are
     the stop and target at sensible levels?"). State the plan neutrally; do
     not tell it the answer you expect.
   - `symbol`: the ticker
   - `horizon`: `intraday` (out the same day), `swing` (days to weeks) or
     `position` (months)

   Read `answer`, `recommended_play`, `reasoning_summary`, `verdict` and
   `confidence`. This is a model's opinion, not data:
   - `verdict` is its lean on the stock, not approval of the plan. It can
     read `bullish` while `recommended_play` says "No trade". Go by `answer`
     and `recommended_play`.
   - `confidence` is the model's own figure. Do not present it as a
     probability of the trade working.
   - Levels it mentions (a swing low, a recent high) are its claims. Quote
     them as "the helper puts support near $463", not as checked levels.
   - It repeats a ratio the prompt gives it. The ratio in the answer is the
     one from step 2.

6. **Write the answer:**
   - First line: **take it as planned**, **fix this first**, or **do not take
     it as planned**, with the ratio ("Fix this first: reward to risk is 1.4,
     and the target has to be $516 to reach 2.").
   - The plan in one line: direction, entry, stop, target, risk and reward
     per share.
   - Price now, its time, and the distance to the entry.
   - Anything dated inside the hold, and the expected move against the stop.
   - The second opinion in one or two sentences, marked as an opinion.
   - What would change the answer.

   Use "take it as planned" only when the plan is complete, the levels are in
   order, the ratio is 2 or better at the current price, and no earnings date
   falls inside the hold.

## Rules

- The entry, stop and target are the user's. Never change them silently. A
  suggested change is shown beside the original, with the arithmetic.
- Every market price, date and expected move comes from a tool result in this
  conversation. The only numbers you compute are the ones in step 2 and the
  distances in steps 3 and 4; show how each was worked out.
- This skill does not size the position. If the user gives an account size or
  a dollar risk, shares = dollar risk ÷ risk per share is fair to show. Do not
  suggest how much to risk.
- If the user leads ("this is a great setup, right?"), answer from the ratio,
  the price and the calendar. Do not agree first and qualify later.
- Do not go looking for a better trade or a different stock. Review the plan
  that was asked about.
- If a tool fails, say which check is missing. A plan with no event check has
  not been cleared of events.
- This is a review of the plan's structure, not personal financial advice. Say
  so once, briefly, when the answer is to take it.
