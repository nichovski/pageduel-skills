# PageDuel MCP tool map

54 tools: 24 read, 30 write. Source: https://help.pageduel.com/integrations/mcp-tools (the live
reference wins if this file is older). Write tools answer `read_only` on a read-only connection.

## Read

| Tool | Does |
|---|---|
| `list_sites` | Sites this connection can access (id, name, domain, verified) |
| `get_sites_overview` | Every site with visitors this period, last period and a sparkline |
| `get_analytics` | Traffic and conversion summary with top pages, sources, channels, countries, devices |
| `get_timeseries` | One point per time bucket (visitors, pageviews, revenue) |
| `get_breakdown` | One full ranked dimension (page, source, referrer, utm_campaign, country, device, ...), paged |
| `get_realtime` | Visitors active right now |
| `get_revenue` | Revenue, orders, AOV and attribution by source, campaign and landing page |
| `get_signups` | Signups over time by landing page, source, campaign, country, device (no emails) |
| `get_visitor` | One visitor's journey: source, landing page, events, attribution touches |
| `get_crawlers` | AI and search crawler visits by intent, crawler and page |
| `list_experiments` / `get_experiment` | Experiments; one experiment with variants and goals |
| `get_experiment_results` | Conversion, lift, confidence and winner for the primary goal |
| `list_goals` / `list_funnels` / `get_funnel` | Goals; funnels; step counts and drop-off for one funnel |
| `list_events` | Custom event names seen on a site |
| `list_annotations` | Timeline markers (deploys, campaigns) in a period |
| `list_personalizations` / `get_personalization` | URL personalizations; one with draft, published revision and history |
| `get_site_settings` | Cookieless, DNT, excluded IPs, timezone, currency, share link state (no secrets) |
| `check_install` | Is the snippet loaded and are pageviews arriving |
| `get_notification_prefs` | The user's own email notification settings |
| `suggest_tests` | AI A/B test ideas for one page (needs a plan with AI variants) |

## Write

| Tool | Does |
|---|---|
| `create_site` | New site in the organization |
| `create_experiment` / `update_experiment` | New experiment (DRAFT); change name, pages, optimization |
| `add_variant` / `update_variant` / `set_variant_weights` | Variants (DOM changes or redirect URL); traffic split summing to 100 |
| `launch_experiment` / `pause_experiment` | Start or pause an experiment |
| `create_goal` | Goal on an experiment |
| `create_site_goal` / `update_site_goal` | Site-wide goal (page visit or custom event) |
| `create_funnel` / `update_funnel` | Funnel of 2 to 8 steps |
| `create_personalization` / `save_personalization_draft` | URL personalization and its draft |
| `publish_personalization` / `pause_personalization` / `restore_personalization` | Go live, pause, republish an earlier revision |
| `create_annotation` | Timeline marker |
| `update_site_settings` | Change site settings (only the fields passed) |
| `update_notification_prefs` | Change the user's own notification settings |

Destructive tools (ask first): `delete_variant`, `stop_experiment`, `archive_experiment`,
`declare_winner`, `delete_site_goal`, `delete_funnel`, `delete_personalization`,
`delete_annotation`, `set_share_link`.

Prompts: `weekly_review`, `diagnose_traffic_drop`, `plan_experiment`.
