# Terradium for Cursor

Official Cursor plugin for [Terradium](https://terradium.io): **autopilot blog
posting** for your agent. The agent researches keywords, turns them into a dated
content calendar, writes each article and publishes it, on a schedule or on
demand. It works across every Terradium project on your account.

Terradium also tracks how your site shows up in AI answers (ChatGPT, Google AI
Overviews, Perplexity, Gemini) and finds the questions you are losing, so the
calendar can aim at them.

## This repo is a wrapper

The MCP server runs at `https://mcp.terradium.io`. It is hosted by Terradium
and is not in this repository. What lives here is the listing Cursor needs:

```
.cursor-plugin/plugin.json      manifest
mcp.json                        the connection to the hosted server
skills/terradium-autopilot      plan, write and publish a calendar of articles
skills/terradium-visibility     measure and close gaps in AI answers
assets/logo.svg                 listing logo
```

## Install

Search for **Terradium** in Cursor Plugins (Grok Bot users find the same
listing under Settings, Plugins) and install it. The first time the agent calls
a Terradium tool, Cursor opens a browser window: sign in to Terradium and
approve access. There is no token to copy.

No account yet? Sign up at [app.terradium.io](https://app.terradium.io). New
accounts start with $2 of free credit.

## Pricing

Pay as you go from a prepaid balance, with no subscription:

| Action | Price |
| --- | --- |
| Article, featured image included | $0.50 |
| Keyword research job | $0.15 |
| One AI answer checked | from $0.015 |

Everything else (reading plans, posts, scores, settings) is free. Every paid
tool accepts `dryRun: true`, which quotes the price without spending, and the
bundled skills tell the agent to confirm each paid step with you. `get_prices`
returns the live price table.

## What the agent can do

**Plan.** `start_keyword_job`, `get_keyword_job`, `plan_from_keyword_job`,
`create_plan`, `add_plan_items`, `list_plans`, `get_plan`, `list_plan_items`,
`set_plan_status` (activating a plan is the autopilot switch).

**Write.** `generate_plan_item`, `generate_draft`, `generate_for_gap`,
`list_sessions`.

**Publish.** `get_publishing`, `set_publishing`, `publish_now`, `list_posts`,
`get_post`, `update_post`.

**Measure.** `get_setup`, `get_geo_health`, `get_overview`, `get_ranking`,
`get_head_to_head`, `compare_windows`, `list_gaps`, `list_actions`,
`list_sources`, `list_answers`, plus tools to manage tracked questions and
competitors.

**Account.** `list_projects`, `get_wallet`, `get_prices`, `create_topup_link`,
`list_usage`.

## Use an API key instead of signing in

For a headless agent, create a key in [app.terradium.io](https://app.terradium.io)
under **Agents**, optionally with a monthly spend limit, and add the server to
`.cursor/mcp.json` yourself:

```json
{
  "mcpServers": {
    "terradium": {
      "url": "https://mcp.terradium.io",
      "headers": {
        "Authorization": "Bearer td_mcp_your_key_here"
      }
    }
  }
}
```

That file holds a real key, so keep it out of version control (add
`.cursor/mcp.json` to your `.gitignore`). Agents that can't run MCP at all can
call the same tools over plain HTTP: see
[terradium.io/setup/rest.md](https://terradium.io/setup/rest.md).

## Publishing an update

Cursor lists plugins from public Git repositories and reviews every listing and
update by hand. Submit this repository's URL at
[cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).

## Do not commit a key

No `td_mcp_` value belongs in this repository, in an issue, or in a chat
transcript. If a key leaks, revoke it under **Agents** and create a new one.

## License

MIT. See [LICENSE](LICENSE).
