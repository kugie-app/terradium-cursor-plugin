---
name: terradium-visibility
description: Drive a Terradium project's GEO loop over MCP. Check readiness, read the AI-answer scoreboard, find the questions the site is losing, write an article for one, and publish. Use when someone asks about AI visibility, share of voice, citations in AI answers, tracked prompts, content gaps, or publishing a Terradium article.
---

# Terradium AI visibility

Terradium samples what AI answer engines say about a fixed set of questions, and
records which domains those answers cite. The loop is: see where the project is
not cited, write the article that earns the citation, publish it, then measure
whether the citation rate moved.

One sign-in reaches every project on the account. Call `list_projects` first,
confirm the project with the user, and pass its id as `projectId` to every call.
If the result says `"locked": true`, the key is tied to one project: leave
`projectId` out.

## Read these first

1. `get_setup`. Says what the project still lacks (website URL, tracked
   questions, competitors, at least one sample). If the numbers come back empty,
   this is why. Do not interpret a scoreboard built on no samples.
2. `get_geo_health`. GEO readiness of the site itself, and whether publishing is
   currently allowed (`score`, `canPublish`, `blockedBy`).

`get_geo_health` returns a **stored** report, not a fresh crawl. A `score` of
`unknown` means no recent check, not a failure. A fresh run is the "Run
readiness check" button on AI Visibility in the dashboard, and there is no tool
for it. Say so rather than implying you re-checked the site.

Then pick by the question being asked:

* How are we doing overall: `get_overview`, `get_ranking`.
* Who is beating us, and where: `get_head_to_head`, `list_sources`.
* Did last month actually change: `compare_windows`, `get_prompt_lift`.
* What should we write next: `list_actions` (ready to act on now) or `list_gaps`
  (the full weakness ranking, including questions that cannot be acted on yet).
* Show me the evidence: `list_answers`, then `get_answer` for one in full.

There is no sentiment score. Nothing samples one. Do not invent it.

## Confirm before any write

Ask the user first, every time, for anything that spends money, changes the
schedule, or changes what goes live:

* `run_sample` charges the wallet per AI answer collected. Pass `dryRun: true`
  to quote the price first.
* `generate_draft` and `generate_for_gap` each charge one article (see
  `get_prices`). Check `get_wallet` before promising one.
* `set_visibility_settings` is a cost dial. Cadence times questions times
  engines times runs per prompt is how many paid answers are collected per
  cycle.
* `publish_now` puts an article on the customer's live site. Get the article's
  `contentId` from `list_sessions`.
* `set_review_window` changes when finished articles auto-publish. 0 disables it.
* `set_brand_profile` writes the whole profile, so an omitted field is cleared.
  Read it first when changing one thing.

Batch writes are batched on purpose. Send one `create_prompts` call with twenty
questions, not twenty calls.

## Editing the tracked question set

* Prefer `update_prompts` over delete then create. Rewording in place keeps the
  question's sampled runs, so its citation-lift history stays unbroken.
* Prefer `archive_prompts` over `delete_prompts`. Archiving stops the sampling
  spend and keeps every run it produced, and `restore_prompts` brings it back.
  `delete_prompts` destroys the measured history too.
* `create_prompts` skips questions already tracked, so resending a whole set is
  safe.
* `set_prompt_topics` replaces a question's topics rather than adding to them.
  Resending a full filing plan converges instead of piling up.

## Writing and publishing

Use `generate_for_gap` rather than `generate_draft` when the article is aimed at
a tracked question. Only `generate_for_gap` attributes the result to that
question, which is what lets `get_prompt_lift` later say whether writing it
worked.

Both return immediately. The article is written in the background by a
multi-agent pipeline, so poll `list_sessions` rather than waiting.

Do not call `publish_now` when `get_geo_health` reports `canPublish: false`. The
server refuses it, and publishing into a page engines cannot read achieves
nothing anyway. Report the `blockedBy` list to the user and stop.

`update_post` edits a published article in place and keeps its URL. Use it
instead of publishing a second version.

## Reading numbers honestly

* A window holding three samples is thin data, not a trend. `compare_windows`
  returns both sample counts for exactly this reason. Say when the base is thin.
* `get_ranking` gives a change but not what it changed from. A visibility of 0.4
  after a rise and 0.4 after a fall need different responses.
* `list_sources` is parsed from answers already stored. Nothing is crawled.
  Fetch a competitor URL yourself if you want to know what is on the page.
* `get_brand_profile` decides the language and country answers are sampled in.
  Every field can be empty, which means deployment defaults. Read it before
  assuming a project is sampled in English.

See also the `terradium-autopilot` skill, which plans, writes and publishes a
whole calendar of articles.
