# PageDuel agent skill

Let your AI agent work with [PageDuel](https://pageduel.com/?utm_source=github&utm_medium=skill-repo),
web analytics, A/B testing and revenue attribution in one tool: read traffic, signups and revenue,
check if an experiment is winning, and create goals, funnels and experiments.

Starter is from USD 9/month and Growth from USD 19/month, priced by monthly event volume. Both
include the whole product and MCP access. Every plan starts with a 14-day free trial, no credit card.
[Pricing](https://pageduel.com/pricing?utm_source=github&utm_medium=skill-repo).

The skill uses the PageDuel MCP server (`https://pageduel.com/api/mcp`): 54 tools, 24 read and 30
write. Connect with OAuth (you approve access on a PageDuel consent page, read-only by default) or
with an API key from Settings -> API keys.

## Install

Any agent that reads skills (Claude Code, Cursor, Codex, OpenCode and others):

```bash
npx skills add nichovski/pageduel-skills
```

Claude Code as a plugin (skill plus the MCP server in one step):

```bash
claude plugin marketplace add nichovski/pageduel-skills
claude plugin install pageduel@pageduel-skills
```

Claude and ChatGPT apps: add `https://pageduel.com/api/mcp` as a custom connector. Setup for every
client: [pageduel.com/mcp](https://pageduel.com/mcp?utm_source=github&utm_medium=skill-repo).

## Try it

> Which sources sent the most visitors to my site in the last 7 days, and which of them led to
> signups? Then check if the experiment on my pricing page is winning yet. Don't change anything.

## What it will not do without asking

Launch, pause or stop an experiment, declare a winner, publish a personalization, change site
settings, turn on a share link, or delete anything. Read-only connections can't write at all.

## Also listed on

- [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.nichovski/pageduel): `io.github.nichovski/pageduel`
- [Glama](https://glama.ai/mcp/connectors/io.github.nichovski/pageduel)

## Links

- [MCP setup guide](https://help.pageduel.com/integrations/mcp)
- [Every MCP tool](https://help.pageduel.com/integrations/mcp-tools)
- [Help center](https://help.pageduel.com/)
- Support: hi@pageduel.com

License: MIT-0.
