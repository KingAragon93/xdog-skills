---
name: scorecard
description: >-
  Run the full xDog scorecard on one stock with the xDog Trading MCP tools and
  walk through it: the overall rating, the score on each of the seven axes
  (value, growth, health, analyst, momentum, sentiment, dividend), the weakest
  axis, and what holds the rating back. Use when the user asks "run the full
  xDog scorecard on AMZN", "scorecard for NVDA", "score this stock", "rate
  TSLA on every axis", "what's the overall rating on AAPL", "what's the
  weakest part of the MSFT story", or "what would it take to upgrade it".
---

# Scorecard

One call rates a stock on seven axes and combines them into one rating. The
rating is the least useful part. The value is in the axes: which ones carry
the rating, which one drags it, and which were scored on thin data. A "Buy"
built on a handful of social posts is not the same as a "Buy" built on the
accounts.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names
below are bare names; your client may add a prefix such as `mcp__xdog__`. If no
xDog tools are available, say so and point the user to xdogtrading.com. Do not
rate a stock from memory.

## Steps

1. **Run the scorecard.** Call `xdog_scorecard` with `symbol` and
   `response_format: "json"`. Leave `axes` and `weights` unset unless the user
   asks for a subset or their own weighting. Read:
   - `rating`: a word from Strong Buy to Strong Sell. There are no letter
     grades in this tool.
   - `score`: the combined score, from -1 to +1
   - `confidence`: 0 to 1, for the whole rating
   - `axes`: `value`, `growth`, `health`, `analyst`, `momentum`, `sentiment`,
     `dividend`. Each has `score` (-1 to +1), `computed` (true or false),
     `confidence` (0 to 1) and `detail` (the input behind the score, such as
     "growth rev +11%, eps +22%", "street +0.40 (96 analysts)", "RSI 64",
     "dividend adequate, raised")
   - `conflicts`: where the axes disagree, in words ("health, sentiment,
     dividend positive but value negative")
   - `axes_skipped` and `warnings`: what was left out ("6/7 axes scored;
     skipped: dividend")
   - `as_of`

2. **Walk the axes.** List every axis with its score and its `detail`, highest
   to lowest. For an axis with `computed: false`, say it was skipped and give
   the reason from `detail` ("no/negligible dividend"). A skipped axis is not
   a zero and is not the weakest axis.

3. **Name the weakest axis.** It is the computed axis with the lowest `score`.
   Say whether it is negative (it pulls the rating down) or only the smallest
   positive (nothing is pulling down; it adds the least). Then say which axes
   have low `confidence`: under 0.5 means that axis rests on thin data.

4. **Explain the weakest axis with one more call.** The scorecard's `detail`
   is one short line. To say why the axis is weak, call the tool behind it:
   - `value` → `xdog_valuation` (`symbol`). Read `verdict`, `headline`,
     `key_metrics`, `quality_gate`.
   - `growth` → `financials` (`symbol`, `verbosity: "full"`). Read `trend`,
     `flags`, `cagr`, `fiscal_years`.
   - `health` → `financial_health` (`symbol`). Read `grade`, `headline`,
     `altman_band`, `piotroski`, `flags`, `warnings`.
   - `analyst` → `analyst_ratings` (`symbol`). Read `consensus`,
     `price_target` (`implied_upside_pct`, `trend`), `rating_momentum`.
   - `sentiment` → `sentiment_report` (`query`, not `symbol`). Read
     `verdict`, `source_scores` (`stocktwits`: `bullish`, `bearish`, `tagged`)
     and `convergence`.
   - `dividend` → `income` (`symbol`). Read `safety`, `payout_ratio`,
     `fcf_coverage`, `recent_action`, `flags`.
   - `momentum` → no extra call. The `detail` line (RSI) is the input.

5. **Say what would have to change, within what the output supports.** The
   scorecard returns no weights and no cut-off scores between ratings. So:
   - Do say which axis would have to improve, and which of its inputs from
     step 4 is the cause (the valuation verdict, a health flag, falling
     analyst targets, a dividend rated at risk).
   - Do say when a low-confidence axis is doing a lot of the lifting, so the
     rating could change on little new data.
   - Do not say how many points an axis must gain, what score reaches the next
     rating, or what price or ratio would get there. The tool does not return
     those. If the user asks, say so.
   - If step 4 could not run, name the weakest axis, give its `detail`, and
     stop there.

6. **Write the answer:**
   - First line: `rating`, `score` and `confidence`, with the date (`as_of`).
   - The seven axes, one line each: score, `detail`, and "thin data" where
     `confidence` is under 0.5. Skipped axes marked as skipped.
   - The weakest axis and why, from step 4.
   - `conflicts`, in the tool's words, if there are any.
   - What would have to change (step 5), and what the tool cannot tell you.

## Rules

- Every score and input comes from a tool result in this conversation. Never
  recall one.
- Use the tool's rating word. Do not turn "Hold" into "leaning Buy", and do
  not invent letter grades.
- Give `confidence` beside the rating every time, and beside any axis where it
  is under 0.5.
- The sentiment axis can rest on very few posts. When it is the top axis, give
  the count from `sentiment_report` if step 4 ran on it, or say the confidence
  is low.
- The growth axis shows a rate over several years. From a very small starting
  year it can be a huge number. Give the years it covers if `financials` ran,
  and do not call it "current growth".
- An axis score is the scorecard's own scale. It is not the same number as the
  score inside the tool behind it (health axis +0.43 came from a health score
  of 0.71). Do not mix them.
- Do not add facts about the company from memory to explain a score (what
  its segments are, why its peers are a poor match). Stay with what the tools
  returned, including the peer list by name.
- If the question is leading ("so it's a strong buy, right?"), answer with the
  rating and the axis that argues against it. Do not agree first.
- The rating is a summary of seven readings, not a price target, not a timing
  call and not personal advice. For an entry, offer `stock-check`. For price
  against earnings, offer `value-check`.
