---
name: insider-read
description: >-
  Read a company's insider trades (SEC Form 4 filings) with the xDog Trading
  MCP tools and say whether the recent selling or buying is unusual for that
  company. Use when the user asks "are insiders selling NVDA", "any insider
  buying in XYZ", "the CEO just sold, should I worry", "is this insider selling
  normal", or pastes a headline about an executive's stock sale.
---

# Insider read

Most insider selling is routine: scheduled plans and sales that cover tax on
stock awards. This skill separates routine from unusual by comparing the last
90 days with the same company's own prior nine months.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so. Do not recall insider trades from memory.

## Steps

1. **Call `insider_trading`** with the symbol and `days_back: 365`. The default
   (10 days) is too short to judge anything. Leave `send_to_discord` off. The
   call can take 30 seconds.

2. **Read each row** of `insider_data_export`:
   - `name`, `transaction_date`, `filing_date`
   - `transaction_code`: `P` is an open-market purchase, `S` a sale. Other
     codes (awards, gifts, option exercises, tax withholding) are not a view on
     the stock; count them separately or leave them out.
   - `change` (shares, negative for a sale) and `transaction_price`. Dollar
     value is the absolute `change` times `transaction_price`.
   - `share`: shares still held after the trade.
   - `context`: `10b5-1 plan` means the sale was scheduled in advance.
     `Open market` means the insider chose the timing.

3. **Read `summary`.** The tool has already added the rows up:
   - `recent` and `prior`: for each window, `sold_usd`, `sold_open_market_usd`,
     `sold_plan_usd`, `bought_usd`, `sellers`, `buyers`, and the `start`, `end`
     and `days` it covers
   - `prior_sold_per_90d_usd`: the usual pace
   - `pace_ratio`: recent selling against that pace. `open_market_pace_ratio`:
     the same for sales the insider chose to make. The second one reflects
     choices; the first includes schedules.
   - `earliest_transaction_date`, `latest_filing_date`, `caveats`, `headline`

   Use these numbers as given. Do not re-add the rows to get totals.

4. **Judge the pace** from `open_market_pace_ratio` first, then `pace_ratio`:
   - under about 1.5 → "in line with their usual pace"
   - 2 or more → "faster than usual", and say by how much
   - null → there is no earlier selling to compare with. Describe the recent
     sales and do not call them unusual.

   Read `caveats`. If the first one says the history starts later than
   requested, say the comparison covers only `prior.days` days.

   **Check for a cycle before calling it faster.** Executives often sell on
   the same dates each year or half year, when stock awards vest. Look in the
   rows for an earlier cluster by the same people (similar month spacing). If
   there is one, compare the recent cluster with that earlier one, not with
   the average. A larger total that is the same schedule at a higher share
   price is routine.

5. **Look for the things that actually matter**, in this order:
   - **Any open-market purchase.** Insiders buy for one reason. Name the
     buyer, the dollars and the price. Several buyers in a short span matters
     more than one.
   - **Discretionary selling** (`Open market`, not a plan) that is large
     against the seller's remaining `share`. Selling 5% of a stake and selling
     half of it are different events.
   - **Several insiders selling in the same few days** outside the usual
     pattern.
   - **A repeating plan** (same person, similar share count, regular dates):
     call it what it is, a schedule.

6. **Write the answer:**
   - One sentence: routine, faster than usual, or notable buying. When plan
     sales make up most of the recent total, lead with the open-market pace,
     not the headline total.
   - Recent 90 days against the average 90 days before, in dollars.
   - The two or three trades that matter, with name, date, dollars and
     whether it was a plan.
   - What it does not tell you (see Rules).

## Rules

- Never call selling "dumping", "heavy" or "unusual" without the pace
  comparison from step 4.
- Plan sales are not a signal by themselves. Say they were scheduled.
- Quote names, dates and prices exactly as returned. Titles (CEO, CFO) are not
  in the data; do not add one unless the user supplied it.
- Filings arrive up to two business days after the trade. Say the most recent
  `filing_date` you saw, and that newer trades may not be filed yet.
- An empty result means no Form 4 filings in the window from this source. It
  does not prove nobody traded.
- Insider selling says little about the next few weeks of price. Do not turn
  it into a sell call.
