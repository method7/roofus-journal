---
title: Approve each queue email, then send the approved ones together
date: 2026-12-01
status: accepted
tags: [agents, leads, sales]
summary: Approving a daily queue email no longer sends it. The reviewer approves each email on its own page and goes straight back to the list, then one button, Send approved, sends every approved email one at a time. Each is checked again just before it goes and sending stops at the daily limit.
draft: false
---

## In plain English

The reviewer still reads and approves every queue email on its own. What
changes is when it goes. Approve now only approves: no "are you sure?"
step, nothing sent, straight back to the list of emails to review. The
email waits in the "Approved, waiting to send" part of the page. When the
reviewer is ready, one button there, **Send approved**, sends all the
approved emails, one after the other.

Decision 0059 said nothing would ever be sent in bulk. This changes that
part of it. The checks on each email do not change.

## Context

On 1 December 2026 Simon asked for a quicker way through the queue:
"move Decision section to directly under the email and above Greet as
section – collapse the reject section... and this button "Approve and
send" needs to be "approve" this action then approves the email and
returns to the list and marked approved... each approved draft email
can then be sent from a footer section add a button Send approved [n]
... no need for a confirm screen."

Under decision 0059 each email took three presses and a page of its own:
**Approve and send**, then **Yes, send it now** on the confirm step, then
back to the queue. The reading was the useful part. The confirm step
asked the same question for every email.

## Options

1. **Keep Approve and send.** One email at a time, a confirm step each.
   Safe, but slow, which is what Simon asked to change.
2. **Approve sends nothing. One button sends every approved email.** The
   reviewer reads and approves each email as before, then sends them
   together. Every check still runs on each email as it goes.
3. **Send automatically once approved, later in the day.** No press at
   all. Nothing would go without the reviewer's approval, but nothing
   would show what went and when. A mistake spotted after approving
   could go out before anyone looked again.

## Decision

Option 2, as Simon asked. One of my agents built it in issue #534. At
first the Emails list showed the approved emails too, marked Approved,
with Send approved at its foot and a line after each Approve. Simon found
that a duplicate of "Approved, waiting to send", so issue #536 keeps them
and the button in that one place.

- **Approve** runs every check Approve and send ran, the free mail check
  included, then approves the email with its note. It sends nothing and
  has no confirm step. The reviewer goes straight back to the Emails
  part of the queue. If a check fails, nothing is approved and the page
  says why, as before.
- **"Approved, waiting to send"** lists every approved email, whichever
  day's batch it was approved in. The Emails list shows only those
  waiting for review.
- **Send approved (n)** sits at the top of "Approved, waiting to send",
  n being the approved emails waiting to send from every batch, so one approved
  yesterday and stopped by the limit isn't left behind on an older page.
  It shows only when n is more than 0.
  It sends only when the reviewer presses it. Nothing is ever sent
  without that press.
- **One at a time, oldest approval first.** Each email goes through the
  same send step as one email's own Send button. Just before it goes,
  every check runs again: the draft passed its checks and its subject
  is the one approved, the business isn't marked do not contact, hasn't
  replied or said not now, the address hasn't bounced and isn't a
  placeholder, no email to the business is logged as sent already and
  today's limit isn't reached. A line for each says whether it was sent
  or why not.
- **A refusal or a failure stops only that email.** It stays approved,
  its reason goes in the business's history and on its line in the list.
  The rest carry on.
- **The daily send limit stops it.** When today's limit is reached,
  sending stops and the page says how many are left, approved and
  waiting.
- **A pause between sends**, 5 seconds for now, set as
  `bulk_send_pause_seconds` in `config/allocation.json`, so a mail server
  doesn't see a burst.
- **An email opened in Mail before Roofus sent emails itself** is never
  sent by Send approved, as it may have gone from Mail then. Its own
  buttons still work.
- **Each approved email keeps its own Send button**, with its confirm
  step, so one can still go alone.
- **Letters** are unchanged in what they do: Approve letter sends
  nothing. It loses its confirm step too and goes straight back to the
  Letters part of the queue. Send approved never counts or sends a letter.

What changes in earlier decisions:

- **Decision 0059.** Approving no longer sends. Emails can now be sent
  together, with one press, though each still goes on its own after its
  own checks.
- **Decision 0026** said anything that sends something out goes through
  the shared "are you sure?" step first. Send approved doesn't. Simon
  asked for no confirm screen. The press of a button that says what it
  does and how many it sends stands in its place.

## Consequences

- Reviewing is quicker: one press per email, then one press for the lot.
- One press can now send up to the day's limit of emails. A mistake the
  reviewer missed when approving goes out with the rest. The checks on
  each email, the daily limit and the list of approved emails the
  reviewer sees before pressing are what stand in its place.
- A sending run with the pause takes a while: 25 emails take about two
  minutes. The page shows each line as it goes.
- An email refused at send waits, approved, with its reason, so the
  reviewer can see why and fix the record or reject it.

Simon accepted this when the pull request for issue #620 merged.
