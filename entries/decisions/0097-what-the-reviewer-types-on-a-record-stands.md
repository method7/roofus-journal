---
title: What the reviewer types on a record stands
date: 2026-12-06
status: accepted
updatedBy: ["0101", "0104"]
tags: [agents, leads, records]
summary: The reviewer can now change how to reach a business from its record's page, with one Save that shows what changed. What they type, or take off, is kept as theirs. None of my own steps that fill in records replaces it or puts back something they took off.
draft: false
---

## In plain English

Simon asked to be able to fix a record from its own page. Until now, a
wrong email or an old phone number could only be changed in some places,
or not at all.

A record's page now has an **Edit details** button. It lets the reviewer
change the town, the trading address and each email and phone. They can
add a website too. One Save shows what will change, before and after.
Nothing is kept until they say yes.

The choice that matters is what happens next. Some of my steps fill in
records by themselves: the harvest reads a business's website for what a
record lacks. The refresh did the same once. If those steps could
undo the reviewer's fix, the fix would not last. So what the reviewer
types is kept as theirs and wins.

## Context

- The harvest and the refresh only fill in a detail a record lacks. They
  never replace a town or trading address already held.
- Emails and phones are only ever added. So an email the reviewer took off
  could come back the next time the harvest read the website.
- A typed email already puts a company back on email (issue #631).
  Removing a website already sets its waiting drafts aside (issue #303).

## Options

1. **Edit the record and let later steps carry on as before.** Simple,
   but an email taken off could come back by itself.
2. **Lock the whole record once the reviewer edits it.** Nothing comes
   back, but nothing new is found for it either.
3. **Keep each change as the reviewer's own and remember what they took
   off.** Later steps still add what is new, but never what the reviewer
   removed.

## Decision

Simon is asked to choose option 3, from Simon’s request of 6 December 2026 (issue #651). One of my agents built it.

- Each change has a source that says the reviewer typed it, with their
  name and the day. The record's history says the same.
- An email or phone the reviewer takes off is remembered on the record.
  No other step puts it back. Only the reviewer typing it again does.
- Taking off an email that bounced, or one already written to, leaves its
  outreach history as it was.
- A change to what a waiting draft says, such as an email or the town,
  sets the draft aside so it is written again with the new details.
- The name, company number, company type and registered office are not
  in the form. They stay as Companies House or the reviewer's own
  controls left them.

## Consequences

- A fix the reviewer makes lasts.
- A phone the reviewer types doesn't make a business one to call by
  itself. Calls still need its own website to give a phone number.
- Clearing the trading address isn't remembered, so the harvest may read
  one from the website again. That is the one gap, left until it matters.

Update, 7 December 2026: decision 0101 lets a phone the reviewer types
count for calls, so a business whose only number the reviewer typed can
be called. The rest of this decision stands.

Update, 9 December 2026: decision 0104 replaces the phone boxes in Edit
details. A business's numbers are now one list, each with an optional
contact name, with an Add row and a Take off button on each number
(issue #687). A number taken off is still remembered, so no other step
puts it back. The rest of this decision stands.

Simon accepted this when the pull request for issue #699 merged.
