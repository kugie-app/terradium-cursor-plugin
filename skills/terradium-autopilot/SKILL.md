---
name: terradium-autopilot
description: Put a Terradium blog on autopilot over MCP. Research keywords, turn them into a dated content calendar, write each article, and publish it, on a schedule or on demand. Use when someone wants blog posts written and published for them, a content plan or editorial calendar, keyword research for a blog, what to write next month, or to publish on a schedule.
---

# Terradium autopilot

Autopilot is three things in a row: a **plan** (a dated calendar of articles),
**writing** (each row becomes a finished article), and **publishing** (the
article goes live on the user's blog). Set it up once, and Terradium writes and
publishes on the calendar's dates without anyone asking.

## First: which project, and what it costs

1. `list_projects`. One sign-in reaches every project on the account. If the
   result says `"locked": true`, the key is tied to one project: leave
   `projectId` out. Otherwise confirm the project with the user and pass its id
   as `projectId` to every call. Leaving it out with several projects fails with
   `project_required`.
2. `get_wallet` (or `get_prices`). Terradium is pay as you go: a prepaid balance
   and a price per action, with $2 of credit on a new account. An article is
   about $0.50 with its featured image, and keyword research about $0.15. Read
   the real numbers from `get_prices` rather than quoting these.

Every paid tool takes `dryRun: true`, which returns the price and checks the
balance without spending. Use it to quote before you ask the user to approve.

## The loop

1. `start_keyword_job` with `mode: "seed"` and a few seed keywords, or
   `mode: "domain"` and a domain to mine. **Paid.** Confirm first.
2. `get_keyword_job` until `status` is `"completed"`. It takes a minute or two.
   Poll, don't busy-loop.
3. `plan_from_keyword_job` with the job id and a name. This creates the calendar
   and schedules every cluster in one call. Free.
4. `list_plan_items` to show the user what lands on which day.
5. `set_plan_status` with `"active"` when they approve. **This is the autopilot
   switch:** from then on the scheduler writes each row on its date and charges
   the wallet for it. Say how many articles and roughly what that costs before
   you flip it. A draft plan does nothing.
6. Optional, to write a row now instead of waiting for its date:
   `generate_plan_item`. **Paid** (one article). Confirm first.

## Publishing

Finished articles stay drafts unless auto-publish is on.

* `get_publishing` shows where articles are delivered, whether they go live
  on their own, and how long they wait first.
* `set_publishing` turns auto-publish on or off and sets the review window, the
  delay before a finished article goes live. It decides what appears on the
  user's public site, so confirm every change.
* To publish one article by hand: `list_sessions` lists finished articles with
  their `contentId`; pass that to `publish_now`. It is refused when the site
  fails its GEO readiness checks (`get_geo_health`): report the `blockedBy` list
  rather than retrying.
* `update_post` edits a published article in place and keeps its URL. Use it
  instead of publishing a second version.

## Sizing the plan

Omit `planType` and the plan is sized so every cluster fits. That is almost
always right. With `planType` (`14-day`, `30-day`), clusters that don't fit are
reported back as unscheduled; either re-run without it, or add the rest with
`add_plan_items`.

Weekends are skipped by default, so a 14-day plan holds about ten articles.
Pass `includeWeekends: true` only if the user asks.

Pillar pages are scheduled first, because supporting pages link back to them.
After that, clusters are ranked by search volume against keyword difficulty, so
the cheapest wins come first. You don't need to sort anything yourself.

## Building a plan by hand

If the user already knows what they want written, skip the research:
`create_plan`, then `add_plan_items` with your own rows. Each item needs a title
and a primary keyword. An item with no language inherits the project's default.

## Things to say out loud

* Before any paid step: what it produces and what it costs.
* `plan_from_keyword_job` creates a **draft**. Nothing is written until the
  user approves and you activate it.
* Activating a plan commits to one article per scheduled day. Give the total.
* With auto-publish on, articles go live without a further check. Make sure the
  user knows which mode they are in.
* A low balance pauses the schedule rather than failing silently. `get_wallet`
  lists paused schedules; `create_topup_link` gives the user a link to add funds.

See also `terradium-visibility`: `list_gaps` and `list_actions` show which
questions in AI answers the project is losing, which is a good check on whether
a plan is aimed at the right topics.
