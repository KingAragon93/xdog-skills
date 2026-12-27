# xDog skills

Skills for agents that use the [xDog Trading](https://xdogtrading.com) MCP tools.
A skill is a short set of instructions that tells the agent which tools to call,
in what order, and how to write the answer.

## Install (Claude Code)

1. Connect the xDog MCP server (`https://api.xdogtrading.com/mcp`) as usual.
2. Add the skills once:

```
claude plugin marketplace add KingAragon93/xdog-skills
claude plugin install xdog@xdog-skills
```

Or ask your agent: "install the xDog skills".

## Skills

| Skill | Ask something like |
|---|---|
| `stock-check` | "Is GS a buy here?" |
| `number-check` | "This post says options price a 9% move. Is that real?" |
| `expected-move` | "How big a move is priced into NVDA?" |
| `seasonal-window` | "How does the market usually trade the week after Christmas?" |
| `chart-read` | "What does the NVDA chart look like?" |
| `flow-read` | "What's the options flow on AAPL this week?" |
| `insider-read` | "Are insiders selling TSLA?" |
| `dark-pool-read` | "Is the dark pool activity on AMD unusual?" |
| `week-ahead` | "What should I watch next week?" |
| `option-pick` | "Which call should I buy for a two-week NVDA swing?" |
| `value-check` | "Is AAPL overvalued?" |
| `find-setups` | "What's worth a look today?" |
| `deep-dive` | "Deep dive into NVDA" |
| `smart-money` | "What's the smart money doing in PLTR?" |
| `trade-check` | "Walk me through whether to take this trade" |
| `watchlist-check` | "How's my watchlist looking this morning?" |
| `market-regime` | "What's the market regime, how should I position?" |
| `whats-moving` | "What's moving COIN and how's it being talked about?" |
| `scorecard` | "Run the full xDog scorecard on AMZN" |
| `financials-breakdown` | "Break down HOOD's financials for me" |

Each skill uses only numbers the tools return, and says so when something
cannot be checked.
