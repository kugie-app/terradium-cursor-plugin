# Terradium for Cursor

Official Cursor plugin for [Terradium](https://terradium.io). It connects your
agent to **one** Terradium project over MCP, so the agent can read how visible
that project is in AI answers, find the questions it is losing, write an article
for one of them, and publish it.

Terradium is a GEO (generative engine optimization) platform. It samples what AI
answer engines say about a set of questions, scores where your site is cited and
where a competitor is cited instead, and runs a multi-agent pipeline that plans,
researches, writes and refines the article that closes the gap.

## This repo is a wrapper

The MCP server itself runs at `https://api.terradium.io/api/v1/mcp`. It is
hosted by Terradium and is not in this repository. What lives here is the
listing payload that Cursor needs (the manifest, the MCP connection, a skill,
and this README). There is no product source to build or run.

```
.cursor-plugin/plugin.json   manifest and the token variable
mcp.json                     the connection to the hosted server
skills/terradium-visibility  how an agent should drive the tools
assets/logo.svg              listing logo
```

## Install

Search for **Terradium** in Cursor Plugins (Grok Bot users find the same listing
under Settings, Plugins) and install it. Then open **Configure** and paste your
token into `TERRADIUM_MCP_TOKEN`.

## Get a token

1. Sign in at [app.terradium.io](https://app.terradium.io).
2. Go to **Projects** and open the project you want the agent to work on.
3. Open the **Agent (MCP)** tab and create a token.
4. Copy it. It starts with `td_mcp_` and it is shown once. A lost token is
   replaced, never recovered.

Two things worth knowing about the token:

* It is **project-scoped**. One token is one project. No tool takes a
  `project_id`, so an agent holding the token physically cannot reach another
  project on your account.
* It is not the same thing as a `td_live_` content API key. Those are read keys
  for your website. Do not paste one here.

## What the agent can do

Read: `get_setup`, `get_geo_health`, `get_overview`, `get_ranking`,
`get_head_to_head`, `compare_windows`, `list_gaps`, `list_actions`,
`list_prompts`, `list_competitors`, `list_sources`, `list_answers`,
`list_posts`, `get_post`, `list_sessions`, `get_quota`.

Write: `create_prompts`, `update_prompts`, `archive_prompts`,
`create_competitors`, `set_visibility_settings`, `run_sample`,
`generate_draft`, `generate_for_gap`, `publish_now`, `update_post`,
`dispatch_build`.

Some writes spend money or change what goes live (`run_sample`, the generate
tools, `publish_now`, `set_visibility_settings`, `set_review_window`). The
bundled skill tells the agent to confirm those with you first.

## Test it locally before submitting a change

```bash
ln -s /path/to/terradium-cursor-plugin ~/.cursor/plugins/local/terradium
```

Reload the Cursor window. The Terradium connector appears in Plugins and asks
for `TERRADIUM_MCP_TOKEN` only. Paste a real token, then ask the agent to call
`get_setup` and `get_geo_health`. Both should answer without any browser sign in.

## Publishing an update

Cursor lists plugins from public Git repositories, and reviews every listing and
every update by hand. Submit this repository's URL at
[cursor.com/marketplace/publish](https://cursor.com/marketplace/publish).

## Do not commit a token

No `td_mcp_` value belongs in this repository, in an issue, or in a chat
transcript. The manifest declares the variable, Cursor stores the value, and the
plugin never sees it at rest. If a token does leak, delete it on the Agent (MCP)
tab and create a new one.

## License

MIT. See [LICENSE](LICENSE).
