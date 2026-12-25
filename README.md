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
| `seasonal-window` | "How does the market usually trade the week after Christmas?" |
