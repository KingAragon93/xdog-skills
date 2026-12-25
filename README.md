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

Each skill uses only numbers the tools return, and says so when something
cannot be checked.
