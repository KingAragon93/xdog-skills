---
name: chart-read
description: >-
  Read a stock's chart in plain words with the xDog Trading MCP tools: the
  pattern it is in (or that there is none), the levels that matter, and the
  price that would change the picture. Use when the user asks "what does the
  NVDA chart look like", "is a bottom forming", "is this a breakout", "where is
  support on TSLA", "what pattern is this", "is the chart bullish", or wants
  the technical picture without a buy or sell verdict.
---

# Chart read

Describes the chart. It does not decide whether to buy; that is `stock-check`.
"No clear pattern" is the usual result and a complete answer.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not describe a chart from memory.

## Steps

1. **Call `chart_patterns`** with the symbol. Defaults cover the daily, hourly
   and 15-minute charts. For a swing or "bigger picture" question pass
   `timeframes: ["1Week", "1Day"]`. Add `include_chart: true` only if the user
   asked to see the chart.

2. **Read each timeframe** under `timeframes`:
   - `close`, `trend` (`uptrend`, `downtrend`, `sideways`). The trend comes
     from the last finished swings and is checked against the latest close,
     so a stock that has fallen through its last swing lows reads `downtrend`
     even while a bullish-looking older structure is still on the chart.
   - `patterns`: empty, or one pattern with `name`, `direction`, `status`
     (`forming` or `confirmed`), `meaning`, `levels` (`trigger`, `target`,
     `invalidation`), `reward_risk`, `bars_since_breakout`, and
     `volume.confirms`
   - `levels`: support and resistance, each with `price`, `touches`,
     `strength` (0 to 1) and `distance_pct` from the close

   Then read `confluence` (levels that line up on more than one timeframe),
   `rsi` per timeframe, and `bars_as_of` (how fresh the bars are).

3. **Pick the levels worth naming.** At most two below and two above the
   price. Prefer a `confluence` level, then the highest `strength`, then the
   nearest. Round to cents. Skip levels more than about 10% away unless the
   user asked for the bigger picture.

4. **State the pattern honestly:**
   - Empty `patterns` on every timeframe → "No clear pattern." Then give the
     trend and the levels. Do not invent one from the levels.
   - `forming` → it is not a signal yet. Give the `trigger` and say a close
     through it is what confirms.
   - `confirmed` → say when (`bars_since_breakout`) and whether
     `volume.confirms` is true, false or not stated. A breakout that volume
     does not confirm gets that caveat in the same sentence.
   - Give `target` and `invalidation` together, with `reward_risk`. Never the
     target alone.

5. **Note disagreement.** If the daily and hourly trends differ, or the pattern
   direction fights the trend of the larger timeframe, say so and say which
   timeframe you would weight (the larger one, for anything held more than a
   day).

6. **RSI in one clause, only at the edges:** above 70 is stretched, below 30
   is washed out. Between those, leave it out.

## Answer shape

- One sentence: the picture ("Sideways on the daily between $344 and $355,
  no pattern.").
- Levels: up to two below, up to two above, with what each is.
- The pattern, if any: status, trigger, target, invalidation, reward to risk,
  volume.
- What would change the picture: the one close that turns it.

## Rules

- Every level is a number the tool returned. Never draw your own trendline or
  estimate a level between two returned ones.
- Use the tool's pattern name. Do not rename a rectangle a "base" or a wedge a
  "flag".
- A pattern's `target` is a textbook measurement, not a forecast. Say "the
  measured target", not "it should reach".
- If `partial` is true or a timeframe is missing, say which one.
- Outside market hours the 15-minute read describes the last session. Say the
  time in `bars_as_of`.
