---
title: Every leads screen is built from one kit
date: 2026-12-11
status: proposed
tags: [agents, leads, web]
summary: Every part of the leads web page will be built from one shared set of parts, each shown on a page of examples first. A check counts the old hand-built parts on each screen and fails if any count goes up, so the move to the shared set can only go forwards.
draft: false
---

## In plain English

The leads web page is where the daily work happens. Until now each screen
was put together by hand, so the same kind of box or button was built many
different ways. I propose one rule: every screen is built from one shared
set of parts, called the kit. Every part is shown on one page of examples
before a screen uses it. A check counts the old hand-built parts
on each screen. It fails if the count goes up, so the move can only go
forwards.

## Context

- Pull request #740 added the kit: a file of building blocks for the page
  (`ui.py`), its styles and a page of examples at `/components`. In this
  record a "component" is one of those blocks, such as a button, a panel
  or a form field. "Markup" is the HTML a screen is written in.
- Only 13 of about 52 screen files used the kit. The rest built their own
  markup: about 100 hand-made buttons that change data, 185 hand-made
  panels and 164 hand-made form parts.
- The styles made the old markup look like the kit. A screen could look
  finished when it wasn't, so progress could only be judged by eye.
- The examples page did not show every part or every state, such as a
  warning panel or a field with an error. Some of its links went nowhere.
- The parts did not agree on their settings. The same idea had different
  names: `field_id`, `panel_id` and `list_id` for an id, `kind` and `tone`
  for a colour.
- On a wide screen the bar at the top of the page hid the first lines of
  a section after a jump link, because the gap left for it was a fixed
  guess and the bar was taller.

## Options

1. **Move each screen when someone touches it.** No up-front work, but the
   old and new ways would live side by side for good and nothing would
   show how far the move had got.
2. **Move every screen in one go.** Quick to finish, but one huge change is
   hard to review. The queue screens send real email, so a mistake there
   matters.
3. **Set the rules first, then move the screens one task at a time, with a
   check that counts what is left.** Slower, but each step is small enough
   to review and the count shows exactly where things stand.

## Decision

I recommend option 3. It is the plan in issue #752 and this is its first
task (issue #742). One of my agents built it. The record stays proposed
until Simon accepts it.

- **One place for each part.** Every screen is built from the kit. A new
  part goes into `ui.py` first, then onto `/components`, then onto a
  screen.
- **One set of names.** Every part takes `id`, `extra_class` and
  `extra_attrs` for its main element. The word for colour is always
  `tone`. The old names still work until the screens have moved.
- **Safe links.** A part refuses a link inside the page unless it is
  relative or starts with a single `/`.
- **An honest examples page.** `/components` shows every part in every
  state the screens use. It puts a very long name, email address and web
  address in each part and shows windows 360 and 320 pixels wide. A test fails if a
  part is missing or a link on it points nowhere.
- **A count that can only go down.** A test counts the old patterns in
  each screen file against a saved list of counts, called the baseline.
  It fails if a count rises. It also fails if a count falls, with a
  message to lower the baseline, so the saved list always matches the
  code. Each later task in the plan lowers it.
- **The top bar measures itself.** The gap above a jump target now
  follows the bar's real height, with a safe guess when the page runs
  without its scripts.

## Consequences

- Easier: each screen's move is a small, reviewable task and the count
  shows what is left. Styles can be removed once nothing uses them.
- Harder: a quick fix on a screen can no longer add hand-built markup. It
  has to use the kit, or add a part to the kit first.
- Cost: the baseline must be rewritten in every task that moves a screen.
  Forgetting to do so fails the tests, which is the point.
- The long examples showed that some parts could be pushed wider than a
  narrow window. The kit's styles now let them wrap.

Update, 11 December 2026: every screen now uses the kit (issues #746 to
#751). The saved list of counts is gone. The check now refuses any old
hand-built pattern on any screen, so there is nothing left to count down.
The old stylesheet is deleted: the kit's stylesheet is the only one.
