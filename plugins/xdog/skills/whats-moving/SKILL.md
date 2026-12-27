---
name: whats-moving
description: >-
  Explain what is moving one stock and how people are talking about it, with
  the xDog Trading MCP tools: the dated headlines behind the move, the social
  read from StockTwits and from X, and whether the news and the crowd agree.
  Use when the user asks "what's moving COIN", "why is NVDA up today", "why
  did TSLA drop", "what's the news on AMD", "how is COIN being talked about",
  "what's the sentiment on PLTR", "what are people saying about SOFI", or "is
  everyone bearish on X". For a market-wide list of movers, use find-setups.
---

# What's moving it

One stock: how far it moved, the headlines that could explain it with their
dates, and how two different crowds are talking about it. The two sentiment
tools measure different things and often disagree. The answer shows each one
separately and never blends them into a single "sentiment is bullish".

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so and point the user to xdogtrading.com. Do not explain a
move from memory.

## Steps

1. **Size the move.** Call `price` for the symbol. Read `day_change_pct`,
   `session_date`, `session_close`, `prev_close`, `last_price`, and
   `extended_session` with `extended_change_pct`. This is the move the rest of
   the answer has to explain. If `session_date` is not today, say which
   session the move belongs to.

2. **Pull the headlines.** Call `news` with `symbol` and `limit: 10`. Read:
   - `articles`: `headline`, `source`, `created_at`, `summary`, `url`. These
     are the dated items. The per-article `sentiment` field is usually empty:
     do not report one.
   - `analysis`: a written note produced by a model, with its own "SIGNAL"
     line and its own list of headlines. Use it to find the theme. A figure
     or date that appears only in `analysis` and in no `articles` row is
     unconfirmed: either leave it out or say "the tool's summary says".
     Never pass on its SIGNAL line as a recommendation.

   Work out the age of each article from `created_at` against today's date.
   Keep the ones from the session of the move and the two days before it as
   candidate catalysts. Older ones are background.

3. **Read the StockTwits crowd.** Call `sentiment_report` with `query` set to
   the symbol and `mode: "deep"`. Read:
   - `source_scores.stocktwits`: `bullish`, `bearish`, `tagged`,
     `total_messages`, `messages_per_hour`. This is a count of the bullish
     and bearish tags on the most recent messages about the stock.
     `tagged` is the sample size, and it is often only a few dozen.
   - `source_scores.price_momentum`: `rsi`, `close`. This is the chart, not
     opinion.
   - `verdict`: `verdict`, `score`, `confidence`. It blends the sources
     above, so it can read "neutral" when the crowd is split or when one
     source cancels another.
   - `convergence`: `level`, `detail`
   - `divergence`: null most of the time. When present, it flags sentiment
     at an extreme against the stock's own history.
   - `data_summary.sources_ok` of `sources_total`, and `partial`

4. **Read X.** Call `grok_sentiment` with `query` set to the symbol, `mode:
   "symbol"` and `lookback_hours: 24`. On a weekend or a Monday morning use
   `72` so the window covers the last session. Read `verdict`,
   `aggregate_score` (from -1 to 1), `confidence`, `summary`,
   `citations_count` and `fetched_at`. This is a model's reading of recent
   posts on X: a narrative, not a count. `sources` is often empty, so there
   may be no individual posts to quote. This call takes about ten seconds.

5. **Decide whether they agree.** Line up three things: the direction of the
   move, the tone of the dated headlines, and each social read.
   - All point the same way: say so, with the numbers.
   - News is bad but the stock is up, or the reverse: say the move is not
     explained by the headlines. Do not invent the missing reason.
   - StockTwits and X disagree: give both with what each measured ("16
     bullish and 15 bearish tags; the X read is bearish at -0.8"). The X read
     reacts to the last day's story. The tag count is a small sample of
     whoever posted most recently.
   - No article inside the window: say there is no fresh headline, and that
     the move may be the sector, the market, or nothing the tools can see.

6. **Write the answer:**
   - First line: the move and the most likely catalyst with its date, or "no
     clear catalyst in the headlines".
   - **Headlines:** up to four, newest first, each with its date and source.
   - **StockTwits:** bullish against bearish tags, the sample size, and the
     pace of messages.
   - **X:** the verdict, the score, and the summary in one sentence.
   - **Do they agree:** one or two sentences.
   - What is missing or thin: a small sample, a failed source, an old
     headline.

## Rules

- Every number, date and headline comes from a tool result in this
  conversation. If two results give different figures for the same thing
  (the size of a loss, a price target), give both and name where each came
  from.
- Give each headline its date. Never call a three-day-old item "today's
  news".
- A headline near a move is a candidate reason, not a proven cause. Say
  "likely" or "the headline that fits", never "because".
- Do not merge the two social reads into one word. Name the source each
  time: StockTwits tags, or the X read.
- Do not use "heavy", "surging" or "overwhelming" for sentiment unless a
  count backs it. Thirty tagged messages is a thin sample: say the number.
- If the user's question assumes an answer ("everyone's bearish, right?"),
  check it against the counts and say what they show.
- Sentiment describes talk, not where the price goes next. Do not turn it
  into a buy or sell call. If the user wants one, offer a full check of the
  stock.
- If a call fails, name the missing part and answer with the rest.
