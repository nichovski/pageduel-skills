---
name: pageduel
description: Read web analytics, A/B test results and revenue attribution on PageDuel through its remote MCP server, and create goals, funnels, experiments and URL personalizations. Use whenever someone asks an agent "how is my traffic", "where did signups come from", "which source made money", "is my A/B test winning", "set up a funnel", "make an experiment for my pricing page", "why did traffic drop", "is the snippet installed", or names PageDuel or pageduel.com - even if the word "skill" is never used.
version: 1.0.0
metadata:
  openclaw:
    homepage: https://pageduel.com/mcp?utm_source=agent-skill&utm_medium=skill
---

# PageDuel

PageDuel (https://pageduel.com) is web analytics, A/B testing and revenue attribution in one tool. A
site adds one small JavaScript snippet; PageDuel tracks visitors, goals, funnels and purchases, runs
experiments on the same data, and ties each sale back to the source, campaign, page and variant that
earned it.

Two plans: Starter from USD 9/month and Growth from USD 19/month. Price follows monthly event volume
(10k up to 10M+), not features. Both plans include the whole product and MCP access. Every plan
starts with a 14-day free trial, no credit card. Details: https://pageduel.com/pricing

This skill works through the PageDuel MCP server. It needs no CLI.

## Connect once

Server URL: `https://pageduel.com/api/mcp` (Streamable HTTP). Two ways to connect:

**OAuth (no secret to copy).** OAuth 2 with PKCE (S256) and dynamic client registration. The client
finds the endpoints at `https://pageduel.com/.well-known/oauth-authorization-server`, registers
itself, and opens the PageDuel consent screen. There the user picks the organization, **read only**
(the default) or **read and write**, and all sites (the default) or only some. Access lasts 30 days.
There is no refresh token: after 30 days, or on a 401, connect again.

- **Claude (web, desktop):** Settings -> Connectors -> Add custom connector -> paste the URL -> Connect.
- **ChatGPT:** Settings -> Connectors -> create -> paste the URL -> OAuth.
- **Claude Code:** `claude mcp add --transport http pageduel https://pageduel.com/api/mcp`, then
  `/mcp` -> pageduel -> authenticate.

**API key (clients with custom headers).** The user creates a key in PageDuel under
**Settings -> API keys**, read-only or read-write, optionally limited to some sites. The client
sends it as `Authorization: Bearer pd_...`. For example in Cursor (`.cursor/mcp.json`):

```json
{ "mcpServers": { "pageduel": {
  "url": "https://pageduel.com/api/mcp",
  "headers": { "Authorization": "Bearer pd_your_key" } } } }
```

Never ask the user to paste a key into the chat, and never forward a key or token to another service.

No PageDuel account yet? Start the free trial:
https://pageduel.com/signup?utm_source=agent-skill&utm_medium=skill

## Start every session

1. Call `list_sites`. Most tools take a `siteId` from there. One connection = one organization.
2. Write tools need write access. On a read-only connection every write tool answers `read_only`.
   Tell the user to reconnect and pick **Read and write** (OAuth) or use a read-write key. Don't
   work around it.
3. Read before you write: look at the experiment, goal or funnel before you change it.

## Permissions

| Access | Allows |
|---|---|
| Read only (default) | All 24 read tools: sites, analytics, revenue, signups, experiments and results, goals, funnels, events, annotations, personalizations, settings, install check, test ideas. |
| Read and write | Also the 30 write tools: create and run experiments, goals, funnels, personalizations, annotations, site settings, share links. |
| Site limit | A key or OAuth grant can cover all sites or only some. `create_site` still works across the organization. |

Rate limit: 2,000 requests a day on Starter, 5,000 on Growth, reset at 00:00 UTC. Over the limit the
server answers 429 with `Retry-After`.

## Jobs

### How is my traffic

- One site, one period: `get_analytics {siteId, period}` (top pages, sources, channels, countries,
  devices, and the previous period to compare with).
- Trend or spike: `get_timeseries`. A full ranked list (page, source, referrer, utm_campaign,
  country, device and more): `get_breakdown`, paged with `limit` and `offset`.
- Right now: `get_realtime`. All sites at a glance: `get_sites_overview`.
- Ranges: `period`, or `from` and `to` as `YYYY-MM-DD` (both together). `filters` uses the dashboard
  filter names (`source`, `country`, `path`, ...).

### Where do signups and money come from

- Signups by landing page, source, campaign and country: `get_signups`. One visitor's journey:
  `get_visitor` (ids from `get_signups` recent rows).
- Revenue, orders and attribution by source, campaign and landing page: `get_revenue`.

### Check an experiment's results

1. `list_experiments {siteId}`, then `get_experiment` for variants and goals.
2. `get_experiment_results` gives conversion, lift, confidence and the winner for the primary goal.
3. Say plainly if the test is not done yet (low confidence or few visitors). Do not call a winner
   the numbers don't support.

### Set up goals and funnels

- Site-wide goal: `create_site_goal` (`PAGE_VISIT` with a path, or `CUSTOM_EVENT` with an event
  name). See existing ones with `list_goals` and event names with `list_events`.
- Funnel: `create_funnel` with 2 to 8 steps; read it with `get_funnel` (drop-off per step).
- Experiment goal: `create_goal` (only for an experiment).

### Create an experiment

1. Ideas for a page: `suggest_tests {siteId, path}` (needs a plan with AI variants).
2. `create_experiment` -> starts as DRAFT. `add_variant` (visual DOM changes or a redirect URL),
   `set_variant_weights` (must cover every variant and sum to 100), `create_goal`.
3. Show the user the setup. **Launch only after they say yes:** `launch_experiment`.

### Personalize a page by URL

`create_personalization` -> `save_personalization_draft` -> ask -> `publish_personalization`. It
goes live on the site within about a minute. `pause_personalization` and
`restore_personalization` undo it.

### Traffic dropped or no data

- `check_install` tells if the snippet loaded (`verified`), if pageviews arrive (`receiving`) and
  when the last event came.
- Mark deploys or campaigns on the timeline with `create_annotation`; read them with
  `list_annotations`.
- The server also offers three prompts: `weekly_review`, `diagnose_traffic_drop`, `plan_experiment`.

## Rules for the agent

- **Ask before anything that changes a live site or can't be undone:** launching, pausing, stopping,
  archiving an experiment, declaring a winner, publishing or restoring a personalization, any delete,
  turning a share link on or rotating it, and site settings changes.
- Writes are not idempotent. Calling `create_experiment`, `create_site_goal` or `create_funnel` twice
  makes two. Check with a list tool before you retry.
- `get_visitor` and `get_signups` show visitor journeys. Show only what the user asked for and never
  send it to another service.
- Numbers come from the tools. Don't guess traffic, revenue or results.

## More

- Quick tool map: `references/tools.md`
- Setup for every client: https://help.pageduel.com/integrations/mcp
- Every tool: https://help.pageduel.com/integrations/mcp-tools
- MCP overview: https://pageduel.com/mcp?utm_source=agent-skill&utm_medium=skill
- Support: hi@pageduel.com
