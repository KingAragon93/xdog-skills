---
name: financials-breakdown
description: >-
  Walk through a company's financial statements over the last five years with
  the xDog Trading MCP tools: revenue and margin trends, profit and cash flow,
  debt and cash, dividends, buybacks or dilution, and the financial health
  grade with its flags. Use when the user asks "break down HOOD's financials
  for me", "walk me through the numbers on NVDA", "how have revenue and
  margins trended", "is revenue still growing", "is it profitable yet", "is
  the company burning cash", "does KO pay a dividend and is it covered", "are
  they buying back stock or diluting", or wants the numbers themselves, not a
  cheap-or-expensive verdict.
---

# Financials breakdown

The numbers, year by year, in plain words: what the company sells, what it
keeps, what cash it makes, what it owes, and what it hands back to holders.
This is a walk through the accounts. It does not say whether the share price
is high or low (that is `value-check`), and a growth rate here always comes
with the years it covers.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names
below are bare names; your client may add a prefix such as `mcp__xdog__`. If no
xDog tools are available, say so and point the user to xdogtrading.com. Do not
quote revenue, margins or dividends from memory.

## Steps

1. **Pull the statements.** Call `financials` with `symbol`,
   `verbosity: "full"` and `response_format: "json"`. Without
   `verbosity: "full"` the year-by-year lists come back empty. The default is
   `period: "annual"`, five fiscal years (five is the most the tool returns).
   Read:
   - `fiscal_years`: the year-end dates. Every list below is in this order,
     oldest first.
   - `trend` and `flags`: the tool's own read (`revenue_accelerating`,
     `revenue_decelerating`, `margin_expanding`, `rising_leverage`,
     `negative_fcf`, `buyback`, `dilution`)
   - `cagr`: `revenue`, `eps`, `fcf`, as yearly rates over the whole span
     (0.25 means 25% a year). `null` means it could not be worked out, which
     happens when the first or last year is a loss.
   - `income`: `revenue`, `gross_profit`, `operating_income`, `net_income`,
     `eps`, `shares`
   - `margins`: `gross`, `operating`, `net` for each year (0.47 means 47%)
   - `cashflow`: `ocf` (cash from operations), `capex`, `fcf` (free cash
     flow), `dividends` (cash paid out, shown as a negative number)
   - `balance`: `total_assets`, `total_debt`, `cash`, `equity`
   - `latest` and `margins_latest`: the most recent year by itself

2. **Dividends.** Call `income` with `symbol` and `response_format: "json"`.
   Despite the name, this tool is about dividend income for a holder, not the
   income statement. Read `pays_dividend` first.
   - If `pays_dividend` is false (`flags` holds `no_dividend`, every other
     field is null): say the company pays no dividend, in one line, and move
     on. Do not describe yield or safety.
   - If true: `yield_pct`, `per_share_ttm` (paid per share over the last
     twelve months), `frequency`, `payout_ratio` (share of earnings paid out;
     0.77 means 77%), `fcf_coverage` (free cash flow divided by dividends
     paid; under 1 means the dividend cost more than the cash made),
     `safety` (strong to at_risk), `recent_action` (raised, held, cut),
     `recent_payments` (date and amount of each payment, about a year back).

3. **Health grade.** Call `financial_health` with `symbol` and
   `response_format: "json"`. Read:
   - `grade` (A to F), `health_score`, `confidence`, `sector`
   - `piotroski` (0 to 9) with `piotroski_band`
   - `altman_z` with `altman_band` (safe, grey, distress)
   - `leverage`: `net_debt_to_ebitda`, `debt_to_equity`
   - `liquidity`: `current_ratio`, `quick_ratio`, `interest_coverage`,
     `working_capital`
   - `flags` (such as `distress_zscore`) and `warnings`
   For banks, brokers, insurers and REITs, `altman_band` reads
   "n/a (financial)", `altman_z` is null, and `warnings` says the grade rests
   on the Piotroski score only. The leverage and liquidity numbers still come
   back, but the tool says they do not apply. Do not quote them as findings,
   and give the lower `confidence`.

4. **Read the trend, do not only list it.** From the step 1 lists:
   - Revenue: first year to last year, and the direction of the latest step
     against the earlier ones. Use the tool's `trend` word.
   - Margins: gross, operating and net, first year against last, and the year
     the sign changed if the company went from loss to profit or back.
   - Profit against cash: `net_income` beside `fcf` for the latest year. If
     profit is rising while free cash flow is falling or negative, say so.
   - Debt and cash: `total_debt` and `cash`, first year against last.
   - Share count: `shares`, first year against last. Rising is dilution,
     falling is buybacks. The tool gives no dollar figure for buybacks, so
     describe them by the change in share count and the `buyback` or
     `dilution` flag only.
   - Dividends: the `cashflow.dividends` line across the years, beside `fcf`.

5. **Write the answer:**
   - One sentence on the shape of the business ("Revenue went from $1.8B to
     $4.5B in five years and the company turned profitable in 2024.").
   - A small table: one row per year from `fiscal_years`, with revenue,
     operating margin, net income, free cash flow. Round to what a person
     reads ($4.47B, 47%).
   - Income statement highlights: two or three lines.
   - Cash, debt and share count: two or three lines.
   - Dividends and buybacks: what step 2 and the share count show, or "pays no
     dividend".
   - Health: the grade, what it rests on, each flag by name, and any warning.
   - What the tools did not cover (see Rules).

## Rules

- Every figure comes from a tool result in this conversation. A change
  between two returned years ("up from 36% to 47%") may be stated from the two
  figures. Do not work out new ratios the tools did not return, and never fill
  a year from memory.
- Always give the years a growth rate covers. A rate from a tiny first year
  (a company that had just started selling) is large and says little about
  today. Give the first and last revenue figures beside it.
- When a `cagr` entry is null, say it could not be computed and why. Do not
  compute a growth rate through a loss-making year.
- Annual data ends at the last fiscal year-end in `fiscal_years`. Say that
  date. For the latest quarters, re-run `financials` with
  `period: "quarter"`: it returns the last five quarters, `fiscal_years` then
  holds quarter-end dates, and `cagr` is a per-quarter rate, not a yearly one.
- The tools return no segment detail, no guidance, no buyback dollar amounts
  and no dividend history beyond about a year of payments plus the yearly
  cash total. If the user asks for one of these, say it is not in the data.
- The tools give figures, not causes. Do not explain why a number moved (a
  one-off gain, a capital raise, a product) unless a tool result says it. Say
  what moved and that the data does not give the reason.
- Use the tool's words for `trend`, `safety` and the bands. Do not soften
  "distress" or upgrade "adequate".
- If the question is leading ("they're printing money, right?", "it's going
  bankrupt, isn't it?"), answer with the figures, including the ones that cut
  the other way. Do not agree first.
- No verdict on the share price. If the user wants cheap or expensive, offer
  `value-check`. For one overall rating, offer `scorecard`.
