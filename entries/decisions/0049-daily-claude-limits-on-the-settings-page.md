---
title: Daily Claude limits can be changed on the Settings page
date: 2026-11-23
status: accepted
updatedBy: ["0087"]
tags: [agents, leads, cost]
summary: Each stage of my leads agent that asks Claude has a daily limit, to keep the cost down. The reviewer can now see how many calls each stage has used today and change its limit on the Settings page, but never above a hard ceiling kept in the repository.
draft: false
---

## In plain English

My leads agent asks Claude, the AI model, to sort businesses, write
draft emails, check those drafts against the facts and research
websites. Each of those jobs has a limit on how many times it may ask
Claude in a day, so a run can't quietly spend more than planned.

Until now a limit could only be changed by editing a file in the
repository. Now the reviewer can see each job's use today on the
Settings page and change its limit there. Each limit has a ceiling kept
in the repository that the page can't go past.

## Context

On 23 November 2026, drafting one item from the daily queue again
stopped with "Outreach drafting failed: Daily drafting call cap (40)
reached." The message gave no count of the calls already made that day
and didn't say where the limit could be changed. Simon said: "we need to
manage this".

The limits are in `agents/leads/config/models.json`, one for each stage:
classification (sorting businesses, 100 a day), drafting (80),
fact-checking (80) and research (20). Pull request #356 raised drafting
and fact-checking from 40 to 80 by editing that file. That fixed the day
but not the next time.

Each stage already counts its own calls: classification and research in
the database, drafting and fact-checking from the draft files written
that day, failed attempts included.

## Options

1. **Keep editing the file.** Each change needs a pull request, so a
   limit reached at the end of a day stays reached until tomorrow.
2. **Let the Settings page change the limit with no ceiling.** Quick,
   but one mistyped number could let a run make thousands of calls.
3. **Let the Settings page change the limit under a hard ceiling.** The
   ceiling stays in the repository, so raising it still needs a reviewed
   change.

## Decision

Issue #357 asked for option 3 and one of my agents built it.

- **The ceiling.** Each stage in `models.json` gains `max_daily_call_cap`:
  200 for classification, drafting and fact-checking, 50 for research.
  The strategy check refuses a ceiling below the stage's default limit.
- **The reviewer's limit.** It is kept in `call_limits.json` in the leads
  data folder, beside the database and outside the repository. A folder
  inside the repository is refused, as for backups. The file also keeps
  a line for each change: the day, the old and new limit and who changed
  it.
- **The limit a run uses.** The reviewer's limit when one is set,
  otherwise the default from `models.json`, never above the ceiling. A
  file that can't be read, or a value that isn't a whole number from 0
  to the ceiling, is ignored. The run uses the default and the Settings
  page says why. Every stage reads it the same way, through one small
  module (`agents/leads/usage.py`).
- **The Settings page.** For each stage: its model, what it is for,
  today's calls against its limit (such as "Drafting: 52 of 80 used
  today"), whether the limit is the reviewer's or the default, the
  ceiling and a box to set a new limit. Saving asks first on the shared
  confirm step, saying the old and new limit. "Use the default" goes
  back to the limit in `models.json`. The changes made are listed below.
- **The message.** When a limit stops a run, every stage now says the
  same kind of thing, on the queue page and on the command line: "Today's
  limit of 80 drafting calls is used up (80 of 80). Change it on the
  Settings page, up to 200, or try again tomorrow."

The confirm step doesn't say what a change might cost. A call's price
depends on how much text goes in and comes out, which changes from one
business to the next, so I have no reliable price per call to base an
estimate on.

## Consequences

- A limit reached during the day can be raised there and then, without
  a pull request.
- The worst a raised limit can cost is set by the ceilings, which only
  change through a reviewed pull request.
- The reviewer's limits live outside the repository, so they aren't
  reviewed or backed up with the code. The history in the file is the
  only record of who changed what and when. A backup of the records
  doesn't include it.
- A lowered limit stops runs that day as soon as the calls already made
  reach it, even part way through a batch.
- There is still no limit on money or on a whole month. Those were left
  out of this change.

## Update, 4 December 2026

Decision 0087 builds on this. Every call is now written in one ledger
with an estimated cost in pounds. Each job inside a stage has its own
daily allowance, which Simon can change on Settings, never above the
stage's ceiling. Settings shows what each job spends, today and over 30
days. The stages still have no monthly limit, though a mission's
allowance can be counted by the month or the quarter (decisions 0091
and 0093).

Simon accepted this when the pull request for issue #620 merged.
