---
name: value-check
description: >-
  Say whether a stock looks cheap or expensive, and how sound the company is,
  using the xDog Trading MCP tools. Use when the user asks "is NVDA
  overvalued", "is this stock cheap", "what's a fair price for AAPL", "what do
  analysts think", "is the balance sheet OK", "is it a good company", or wants
  the fundamentals rather than the chart.
---

# Value check

Three separate questions, answered separately: is the price high or low for
what the company earns, what do analysts expect, and is the company
financially sound. A cheap stock can be a weak company, and the reverse.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not quote ratios or price targets from memory.

## Steps

1. **Valuation.** Call `xdog_valuation` with the symbol (`verbosity: "full"`
   if the user wants the detail). Read:
   - `verdict`, `score`, `confidence`, `headline`
   - `price`, `sector`, `fiscal_period`, `as_of`
   - `growth_basis` and `growth_period_end`: what the growth figures measure.
     `ttm` means the latest four quarters against the four before, ending on
     `growth_period_end`. `annual_filing` means the last fiscal year against
     the one before, which can be close to a year old.
   - `key_metrics`: `pe_trailing`, `pe_forward`, `peg` (with `peg_basis`),
     `ev_ebitda`, `ps`, `fcf_yield`, `rev_growth_yoy`, `eps_growth`, `roe`,
     `analyst_target`
   - `lenses`: each has `score`, `computed` and `detail`
   - `quality_gate`: `passed` and `flags`
   - `peers_used`, `lenses_skipped`, `warnings`

2. **Analysts.** Call `analyst_ratings`. Read:
   - `consensus`: counts of buy, hold and sell, `total`, `label`
   - `price_target`: `consensus_target` (the current consensus, the same
     figure `xdog_valuation` shows as `analyst_target`) with
     `implied_upside_pct`; `target_low` and `target_high` (how far analysts
     disagree); `trend` (`falling` means targets are being cut, `rising`
     raised); `avg_12m`, `avg_3m`, `avg_1m` (the average target issued in
     each window, which is what `trend` is read from)
   - `consensus_basis`: normally `current`. `12m_average` means there was no
     current consensus and the figure is an average of every target issued in
     a year, which lags. Say so, and give `recent_target` beside it.
   - `warnings`
   - `rating_momentum`: `upgrades`, `downgrades`, `trend`
   - `rating_changes`: the upgrades and downgrades behind those counts, with
     firm and date. (`recent_changes` is the newest notes of any kind, mostly
     reiterations. Do not read it as a list of changes.)

3. **Soundness.** Call `financial_health`. Read the grade, the bands for
   bankruptcy risk and financial strength, the debt and coverage figures, and
   `flags`.

4. **Put them side by side.** State each of the three in one line, then say
   whether they agree:
   - Cheap, sound, analysts positive → the three agree.
   - Cheap but weak health or a failed `quality_gate` → it may be cheap for a
     reason. Name the flag.
   - Expensive but growing fast → say what growth the price assumes
     (`peg`, `rev_growth_yoy`), and that the price depends on it continuing.
   - Analysts positive but targets falling (`price_target.trend`) → say both.

5. **Write the answer:**
   - One sentence with the verdict and the reason ("Screens expensive: 38
     times forward earnings against peers near 25, with growth slowing.").
   - Three short lines: price, analysts, soundness.
   - The two or three numbers that carry the verdict, each with what it is
     compared with.
   - What is missing or weak in the data (`lenses_skipped`, `warnings`, low
     `confidence`, few analysts).

## Rules

- Use the tool's verdict word. Do not upgrade "fair" to "cheap".
- A ratio needs a comparison: against peers (`peers_used`), the sector, or the
  company's own growth. Never call a P/E high or low by itself.
- An analyst target is an opinion with a date, not a fair value. Give the
  range (`target_low` to `target_high`) with it, and the number of firms
  behind it from `consensus_firms`. Under five is thin. `consensus.total`
  counts ratings, and `targets_issued_12m` counts targets issued, so neither
  is the number behind the target.
- Quote upside from `implied_upside_pct` only. Never work it out from
  `avg_12m`: that average includes targets that have since been revised.
- When `trend` is `falling` or `rising`, say targets are being cut or raised
  in the same sentence as the upside.
- Say what period the growth figures cover (`growth_basis`,
  `growth_period_end`). When the basis is `annual_filing`, give
  `fiscal_period` and say how old it is.
- If `computed` is false for a lens, or it is in `lenses_skipped`, do not use
  that lens, and say it was skipped.
- Banks, insurers and other financials: several measures do not apply. Follow
  the tool's bands when they say "n/a".
- Valuation says nothing about the next few weeks. Do not turn it into a
  timing call. For timing, offer `stock-check`.
