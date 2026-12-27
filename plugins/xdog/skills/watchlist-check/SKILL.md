---
name: watchlist-check
description: >-
  Go through the user's saved watchlist with the xDog Trading MCP tools: every
  name with its live price, the day's change and the move since it was saved,
  and the few that need attention. Use when the user asks "how's my watchlist
  looking", "check my watchlist", "how are my stocks doing this morning",
  "what's on my list", "anything on my watchlist I should look at", "show me
  the xDog List", or asks to "add NVDA to my watchlist" or "take TSLA off my
  list".
---

# Watchlist check

Every saved name on one screen, then the two or three that deserve a second
look and why. A watchlist is a list of things to watch: a name being up or down
is a fact about the list, not a reason to buy or sell it.

## Needs

The xDog Trading connector (`https://api.xdogtrading.com/mcp`). Tool names are
bare names; your client may add a prefix such as `mcp__xdog__`. If no xDog tools
are available, say so and point the user to xdogtrading.com. Do not list
prices from memory.

## Steps

1. **Pick the list.** `list_name: "my"` is the user's own saved list and the
   default. Use `list_name: "xdog"` only when the user asks for the xDog List
   (the curated list). If they ask for both, make two calls and keep the two
   lists apart in the answer.

2. **Read it.** Call `watchlist` with `action: "show"` and the `list_name`.
   Read:
   - `count` and `max_items`
   - `items`, one per name: `symbol`, `price`, `day_change_pct`,
     `since_added_pct`, `entry_price` (the price remembered when it was saved),
     `added_at`, `note`
   - `partial`, `message`, `disclaimer`, `error`

   If `count` is 0, say the list is empty, offer to add a name, and stop.
   The result carries no timestamp, so step 4 is what dates it.

3. **Flag what needs attention**, at most five names, using only these tests:
   - **Moved today:** `day_change_pct` of 3% or more in either direction. If
     nothing reached 3%, name the single biggest gainer and loser and say the
     list is quiet.
   - **Moved since saved:** `since_added_pct` of 15% or more in either
     direction. Give it with `entry_price` and the `added_at` date.
   - **Crossed a level in its own note:** when `note` names a price (a
     trigger, a stop, a target, a buy zone) and `price` is now on the other
     side of it. Quote the note's level and the price.
   - **Stale note:** when `note` refers to a date that has passed (an earnings
     date, a deadline). Say the note is out of date. Do not act on it.

4. **Date it and check the flagged names.** Call `price` for each flagged
   name (if none were flagged, for the first name on the list). Read
   `session_date`, `last_trade_time`, `session_close`, `prev_close`,
   `day_change_pct`, `latest_rsi`, `extended_session` and
   `extended_change_pct`.
   - `session_date` is the session every number on the list belongs to. If it
     is not today (a weekend, a holiday, before the open), say "as of the
     close on <date>", not "this morning".
   - When `extended_session` is set, give `extended_change_pct` as the
     pre-market or after-hours move, separate from the day's change.
   - `price` and `watchlist` can differ by a few cents or a few hundredths of
     a percent. For a flagged name use the `price` tool's figures and do not
     mix the two in one line.

5. **Add or remove, only when asked in this message.**
   - Add: `watchlist` with `action: "add"`, `symbol`, and `entry_price` and
     `note` if the user gave them. If they gave no price, call `price` first
     and pass `last_price` as `entry_price`, and tell them that is what was
     saved.
   - Remove: `action: "remove"`, `symbol`.
   - `action: "clear"` empties the whole list. Use it only when the user asks
     to clear the list, and confirm first.
   - The xDog List is read-only: `add`, `remove` and `clear` work on `my`
     only.
   - Never add, remove or clear because a name looks good or bad. Suggest it
     and let the user decide.

6. **Write the answer:**
   - First line: the session date, how many names, how many are up and down
     on the day.
   - A table, one row per name: symbol, price, day change, change since
     saved, saved price. Sort by day change. For a list longer than about
     fifteen names, show the five biggest gainers and five biggest losers on
     the day and say how many were left out.
   - **Needs attention:** one line per flagged name with the test it met and
     the numbers.
   - For the xDog List, repeat `disclaimer` once.
   - Offer one next step: a full check of a flagged name.

## Rules

- Every price and percentage comes from a tool result in this conversation.
- "Up 34% since saved" compares with `entry_price`, the price remembered when
  the name was saved. It is not the user's profit: the tool does not know
  whether they bought it, or at what price. Never call it a gain or a loss.
- If `since_added_pct` or `entry_price` is missing for a name, show a dash.
  Do not work one out from memory.
- A flag is a reason to look, not a verdict. Do not say buy, sell, trim or
  hold from this list alone.
- If `partial` is true or `error` is set, say which names have no price. Do
  not fill them in.
- Notes are the user's own words from the day they saved the name. Quote
  them, with the date, and do not treat an old plan as current.
- This is a status report, not personal financial advice.
