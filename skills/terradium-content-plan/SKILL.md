---
name: terradium-content-plan
description: Build and run a Terradium editorial calendar over MCP. Research keywords, cluster them into pages, schedule one article per working day, activate the plan, and generate a row. Use when someone asks for a content plan, an editorial calendar, keyword research, what to write next month, or wants to publish on a schedule.
---

# Terradium content plans

A plan is a dated run of articles, one per working day. It is built from keyword
clusters, not from ideas: one page cluster becomes one article, and the cluster
supplies the primary keyword, the supporting keywords, and the search volume that
decides what gets written first.

Creating a plan does not invent titles. An empty plan is a shell with dates in
it. Something has to fill the days, and that something is keyword research.

## The loop

1. `start_keyword_job` with `mode: "seed"` and a few seed keywords, or
   `mode: "domain"` and a domain to mine. **This spends money.** Confirm with the
   user first. It consumes one research run from the billing period's allowance
   and real provider cost.
2. `get_keyword_job` until `status` is `"completed"`. It runs for a minute or
   two. Poll, do not busy-loop.
3. `plan_from_keyword_job` with the job id and a name. This creates the calendar
   and schedules every cluster in one call.
4. `list_plan_items` to show the user what landed on which day.
5. `set_plan_status` with `"active"` when they approve. **Nothing generates until
   you do this.** A draft plan sits there.
6. `generate_plan_item` to write one row on demand. **This spends a generation
   from the quota.** Confirm first, and check `get_quota`.

## Sizing the plan

Omit `planType` and the plan is sized so every cluster fits. That is almost
always what you want.

Give `planType` (`14-day`, `30-day`) and the plan is that long, so clusters that
do not fit are reported back as unscheduled rather than scheduled. The tool tells
you the count. Do not quietly ignore it: either re-run without `planType`, or add
the rest with `add_plan_items`.

Weekends are skipped by default, so a 14-day plan holds about ten articles, not
fourteen. Pass `includeWeekends: true` only if the user asks.

## Order is not arbitrary

Pillar pages are scheduled first, because the supporting pages in a cluster link
back to them and publishing a supporting page first points at nothing. After
that, clusters are ranked by search volume weighted against keyword difficulty,
so the cheapest wins come first.

You do not need to sort anything yourself. `plan_from_keyword_job` does it.

## Building a plan by hand

If the user already knows what they want written, skip the research:
`create_plan`, then `add_plan_items` with your own rows. Each item needs a title
and a primary keyword. Everything else is optional, and an item with no language
inherits the project's default.

An item dated past the plan's end stretches the plan rather than being dropped.

## Things worth saying out loud

* Research costs money and so does every generation. Say so before spending, and
  say what it will produce.
* `plan_from_keyword_job` creates a **draft**. Tell the user the plan will not
  run until they approve it.
* A plan is per project, and so is your token. One token cannot build a calendar
  for a different project.
* Do not point at a standalone keyword API instead of these tools. Terradium's
  research is metered against the user's quota and clustered by the same model
  the rest of the product uses, so results from elsewhere will not schedule.

See also the `terradium-visibility` skill, which covers where the gaps are in the
first place. `list_gaps` and `list_actions` are a good sanity check on whether a
plan is aimed at the questions the project is actually losing.
