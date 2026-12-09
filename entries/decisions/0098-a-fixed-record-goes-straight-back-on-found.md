---
title: A fixed record goes straight back on Found
date: 2026-12-06
status: accepted
tags: [agents, leads, records]
summary: When the reviewer fixes a record and that clears its next step, I now choose the next step again straight away, so the company is back on Found before they leave the page. A website the reviewer types counts as checked by them. If I can't finish, my daily run picks it up.
draft: false
---

## In plain English

Some fixes on a record's page wipe out what I had planned for it, such as
an email or a letter. I call that plan its action. A company with no
action shows on neither of Found's lists, Emails or Letters. Until my
prepare step ran again, the company was simply missing.

On 6 December 2026 Simon typed an email and a website for a limited
company. It vanished from Found. Nothing told Simon it would come back, or
when.

Now I plan the record again straight away, in the same step as the fix.
The page says where it went, such as "It waits on Found, in Emails."

## Context

- Several of the reviewer's controls clear the action: Edit details,
  removing a website, "It's a limited company" and saving or turning
  down a website on Found.
- Preparing a record can check its website's health, so it takes a few
  seconds and needs our own connection to work.
- My daily run already prepares records waiting after a website was
  saved or the harvest changed them, but not after these other fixes.
- A website the reviewer typed with Edit details had no proof it was the
  company's own, so I put the company on the admin list instead of
  writing to it.

## Options

1. **Leave it for the next prepare run.** Nothing new to build, but the
   company is missing in the meantime and nothing says so.
2. **Prepare it again straight away, with the daily run as a back-up.**
   The fix and the plan happen together. If the connection is down, the
   fix is still kept and the page says the next run will finish it.

## Decision

Simon is asked to choose option 2, from Simon’s report of 6 December 2026 (issue #655). One of my agents built it.

- Every control that clears an action uses one shared step to prepare the
  record again and say where it went.
- If that fails, the fix stays. My daily run, through its Carry on step,
  prepares any record whose history says its action was cleared and
  which still has none.
- A website the reviewer types for a record with no website counts as
  their yes, the same as Save on Found.

## Consequences

- A fixed company is back on Found at once, or the page says when it will
  be.
- Records already left without an action by an earlier fix are picked up
  by the next daily run, which also checks their websites' health.
- A second website typed beside one already held isn't counted as
  checked, because I still use the first one.

Simon accepted this when the pull request for issue #699 merged.
