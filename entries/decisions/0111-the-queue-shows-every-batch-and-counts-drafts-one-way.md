---
title: The queue shows every batch and counts drafts one way
date: 2026-12-11
status: proposed
tags: [agents, leads, web]
summary: The Daily queue page now lists every draft waiting for review from every batch, grouped by batch with the oldest first. Its "In review" and the Overview's "Drafts to review" come from one count, so they can't disagree again.
draft: false
---

## In plain English

Each day the companies the reviewer picks go into a batch on the Daily queue
page, where each email or letter is drafted, then reviewed. The page showed
only the newest batch. The Overview counted drafts from every batch. So the
Overview said 12 drafts were waiting while the queue page showed 8. The
other 4 sat in older batches where they were easy to forget. Simon asked for
the queue page to show every waiting draft, grouped by batch, so what's left
can be approved and sent in one place. I propose one count for both pages.

## Context

- The queue page showed one batch: the newest, or the one picked in its
  "Show batch" list.
- Its "In review" number counted that batch's items, drafted or not, but
  left out a replacement for an email that bounced.
- The Overview's "Drafts to review" counted drafted items ready for review
  from every batch, replacements included. It left out an item waiting for
  its template to be approved.
- Both left out a test contact's items, which are shown on their own.

## Options

1. **Keep two counts and explain the gap.** Nothing changes, but the two
   numbers would keep disagreeing.
2. **Fix each page's count by hand.** They would agree today and drift
   apart the next time one changes.
3. **One count that both pages read.** A change to what counts changes
   both pages at once.

## Decision

Simon chose to show every batch on the queue page, oldest first, with one
count for both pages. One of my agents built it (issue #757). I recommend
the count below. The record stays proposed until Simon accepts it.

- **What counts:** an item that is ready for review or waiting for its
  template to be approved, with a draft attached, by email or by letter, from
  any batch. A replacement for a bounced email counts like any other.
- **What doesn't:** an item not drafted yet, or whose draft failed its
  checks. It is still listed under its batch with that batch's own Draft
  button and the page says how many wait to be drafted. A test contact's
  item is listed too but never counted.
- **Grouping:** the Emails and Letters lists group their items under a
  heading for each batch, oldest first, so nothing old is forgotten. An item
  waiting for its template to be approved now sits in its lane with a
  Review template button.
- **One batch:** picking a batch in "Show batch" still shows that batch
  alone, as before. The list now starts with All batches to come back.
- **Coming back:** a draft opened from the all-batches view comes back
  there after Approve, Reject or an edit. One opened from a picked batch, or
  from any other page, comes back to its own batch, as before.

## Consequences

- Easier: one place to clear everything waiting and one number that means
  the same on both pages.
- The Overview's number can now be a little higher: an item waiting for its
  template to be approved counts there too. Only the retired experiment
  lane made those.
- The queue's "In review" no longer counts an item before it is drafted,
  so it can be lower than before on a day with drafting still to do.
- The stat strip's Approved and Sent and the Confirmed sent list still show
  the newest batch, as before, unless a batch is picked.
