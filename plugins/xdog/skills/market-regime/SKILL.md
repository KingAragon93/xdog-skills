---
name: market-regime
description: >-
  Describe the market backdrop with the xDog Trading MCP tools: the Fed and
  macro regime, the sectors it has favoured, the closest historical analogs,
  the seasonal base rate for the month, and what is actually leading now. Use
  when the user asks "what's the market regime", "how should I position",
  "what's the macro backdrop", "is this a risk-on or risk-off market", "which
  sectors does this environment favour", "what period in history does this
  look like", or "is this a good month for stocks".
---

# Market regime

The backdrop in four parts: the macro regime, the history it resembles, the
seasonal base rate, and what the market is doing right now. The regime says
what has tended to work in markets like this one. The live sector table says
what is working. When the two disagree, the answer says so instead of picking
the tidier story.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so and point the user to xdogtrading.com. Do not describe
the regime from memory: it changes, and the tool carries the date it was last
reviewed.

## Steps

1. **Get the macro regime.** Call `macro_context` with `alert_mode:
   "readonly"`. Add `sector` (`tech`, `biotech`, `pharma`, `energy`,
   `financials`, `consumer`, `defense`, `other`) only when the user asked about
   one sector. Read:
   - `regime`: `label`, `description`, `equity_bias`, `sector_winners`,
     `sector_losers`, `sector_confidence`, `key_risk`, `key_opportunity`,
     `duration_typical`
   - `regime_last_reviewed` and `regime_review_stale`: the regime is a label
     that is reviewed on a date, not a live calculation
   - `historical_analogs`: for each, `period`, `similarity`, `confidence`,
     `what_happened`, `outcome_12m`, `key_risk`, `key_opportunity`
   - `sector_bias` (only when `sector` was passed): `bias`, `note`
   - `alert_signal`: `severity`, `reasons`, `recommended_action`
   - `admin_era_context` and `data_quality_note`

2. **Get the seasonal and live picture.** Call `seasonal_regime` with
   `event` set to the first day of the month as `MM-01`, `symbol: "SPY"` and
   `days_after: 20` (about one month of trading days). Use the current month.
   In the last week of a month use next month, and say which month you used.
   Read:
   - `presidential_cycle`: `label`, `long_run_avg_return_pct`,
     `long_run_positive_rate_pct`, `bias`, and `note` for the years the long
     run covers
   - `seasonality`: `phase`, `expected_shape`, `modern_samples`,
     `sample_size`, `dispersion_note`, `confidence`. `sample_size` counts the
     `modern_samples` rows only. It is not the sample behind the long-run
     cycle numbers.
   - `event_window.stats`, one row per horizon (`days` 1, 3, 5, 10, 20):
     `n`, `up_years`, `median_pct`, `worst_pct` and `worst_year`, `best_pct`
     and `best_year`, `mean_pct`, `mean_without_biggest_pct`. Also
     `dipped_years`, `median_dip_pct`, `history_from` and `note`. The 20-day
     row is the month.
   - `drawdowns`: `last_close`, `last_date`, `ytd_high`,
     `current_from_high_pct`, and in `monthly` the row for the current month
     (`month_return_pct`, `peak_to_trough_pct`): what this month has done so
     far
   - `rotation`: `spy_ret_1m_pct`, `spy_ret_3m_pct`, `leaders`, `laggards`,
     and `rows` (`sector`, `etf`, `ret_1m_pct`, `ret_3m_pct`, `rs_1m_vs_spy`,
     `rs_3m_vs_spy`)
   - `prescription`: the tool's positioning notes
   - `partial` and `warnings`

3. **Check the regime against the tape.** Take each of `sector_winners` and
   `sector_losers` and find its row in `rotation.rows` (tech is XLK,
   financials XLF, energy XLE, real estate XLRE, biotech XBI; defense has no
   row). For each, say whether the last month and the last three months agree
   with the regime, using `rs_1m_vs_spy` and `rs_3m_vs_spy`. A regime "loser"
   that is leading the market, or a "winner" that is lagging, goes in the
   answer in plain words. Do the same if `admin_era_context` names different
   tailwinds from `sector_winners`.

4. **Write the answer:**
   - **Regime.** `label` in one line, what it means, the `equity_bias`, and
     the date from `regime_last_reviewed`.
   - **Sectors.** The regime's winners and losers with `sector_confidence`,
     and next to each what the live table shows. Then the live `leaders` and
     `laggards` with their one-month returns.
   - **History.** Each analog with its `similarity` and `confidence` labels
     and one line on what happened. If there is one analog, or the
     similarity is `low`, say that the match is weak.
   - **Season.** The cycle year with its base rate, then the month: up in
     `up_years` of `n` years, median, worst and best year, and this month so
     far. If the mean and `mean_without_biggest_pct` are far apart, name the
     year that carries the average.
   - **Now.** SPY against its year high, with `last_date`.
   - **Positioning.** What the tools suggest, drawn from `prescription`,
     `key_opportunity`, `key_risk` and `alert_signal.recommended_action`,
     with the disagreement from step 3 stated beside it. End with what would
     change the picture.

## Rules

- Every number, date and label comes from a tool result. The tool leaves
  specific return figures out of some analogs on purpose: do not add them.
- The regime is a reviewed label. Give its review date. If
  `regime_review_stale` is true, say so in the first line.
- Seasonal numbers are base rates. Lead with the count of up years and the
  median, give the sample size and year range, and never say the market
  "will" or "should" do what the average did. The modern cycle-year sample is
  small (`sample_size`): say the number, and keep it apart from the long-run
  cycle average, which covers the years in `presidential_cycle.note`.
- Do not count trading days or sessions by hand ("three sessions left"). Give
  the date instead.
- The cycle year belongs to the calendar year. Around the turn of the year,
  say which year the label describes.
- When the regime and the live sector table disagree, report both. Do not
  drop the one that spoils the story, and do not agree with the user's own
  view ("so it's risk-on, right?") unless the numbers say so.
- "How should I position" gets the tools' general guidance (size, duration,
  which sectors are measured leaders), not a list of stocks to buy. For
  ideas, offer a market scan as a next step.
- If one of the two calls fails, give the half that worked and name what is
  missing.
- This is market context, not personal financial advice. Say so once.
