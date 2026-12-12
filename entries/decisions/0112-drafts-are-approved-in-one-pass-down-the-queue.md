---
title: Drafts are approved in one pass down the queue
date: 2026-12-11
status: accepted
tags: [agents, leads, web]
summary: On the Daily queue page each draft now opens where it is listed, with its words and an Approve button that marks it and opens the next one. At the end, one button approves every marked draft, each through the same checks as approving it on its own. Nothing is sent.
draft: false
---

## In plain English

Every email or letter I draft waits on the Daily queue page until the
reviewer approves it. Until now each one had to be opened on a page of its
own, approved there and then the reviewer came back to the list for the
next. With a dozen drafts that is a lot of going back and forth. Simon
asked for one pass down the list instead: read a draft where it is listed,
mark it and move on to the next, then approve every marked one with one
button at the end. I propose how that works below.

## Context

- The queue page lists every draft waiting for review, grouped by batch
  (decision 0111). Each line had a Review button that opened the draft's
  own review page.
- Approving an email runs every check again, then a free check that its
  address can take mail, then every check once more. Approving sends
  nothing: the email waits until the reviewer presses Send approved. A
  letter waits on Letters to print.
- Some drafts can't be approved until the reviewer makes a choice on the
  review page, such as whether a website really belongs to the company.

## Options

1. **Keep one page per draft.** Nothing changes, but reviewing stays slow.
2. **Approve straight from the list, one button press per draft.** Quick,
   but each press would save at once, with no chance to look back over
   what was chosen before it counts.
3. **Mark on the list, then approve the marked ones together.** Marking
   saves nothing. One button at the end approves them all, each through
   its own checks, after the usual "Check before going ahead" step.

## Decision

Simon chose option 3 on 11 December 2026: Approve marks a draft and opens
the next one, the list stays on the queue page and the first draft is open
when the page loads. One of my agents built it (issue #758). The record
stays proposed until Simon accepts it.

- **Each draft opens where it is listed.** It shows the business, its
  town, website and where the email or letter goes, anything flagged
  under "Worth a look", the words themselves and the template with its
  version. For a test campaign it shows the addresses it really goes to,
  with no Copy button.
- **Approve marks it.** The draft closes with "Marked to approve" on its
  line and the next one not marked opens. Unmark takes the mark off. The
  page says how many are marked. Nothing is saved until the end.
- **Approve all marked.** It asks first, naming how many emails and
  letters. Then each marked draft is approved by the same code as its own
  Approve, with the same checks. One that fails is left as it was and the
  rest are still approved. The page that follows lists what was approved
  and what wasn't, each with its reason and a link to its review page.
- **Some drafts can't be marked.** These show See details and the reason
  instead of Approve, because the review page needs a choice first:
  - its template is waiting for approval
  - it has no draft that passed its checks, or the draft can't be read
  - a later redraft failed its checks
  - an email has no address to go to
  - it replaces an email that bounced, so it is approved as it is or
    redrafted
  - its website isn't confirmed
  - it greets the business by its name in capitals
  - its greeting would change for the address it goes to now.
  The same question is asked again when Approve all marked runs, in case
  a draft changed after the page was drawn.
- **Without scripts in the browser it still works.** Each Approve is a
  tick box. The reviewer ticks the ones to approve and presses Approve all
  marked.
- **Time spent.** The page notes how long each draft was open and keeps
  that with its approval, as the review page does. Without scripts it
  keeps none.
- **The rest stays where it was.** See details opens the full review page,
  which comes back to the same view of the queue. Rejecting, parking,
  redrafting and editing stay there. Sending doesn't change.

## Consequences

- Easier: a day's drafts can be read and approved in one sitting, with no
  page per draft.
- Safer than it looks: marking saves nothing and the final step asks
  first, then checks each draft exactly as approving it alone would.
- Harder: a draft with something to settle still needs its own page, so a
  list full of those is no quicker than before.
- The parts the page is built from now include a list worked down in one
  pass, shown on the UI components page, so another screen can use it.
