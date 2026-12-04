---
title: When an email bounces and another address is known, the same email is offered again
date: 2026-11-28
status: accepted
tags: [agents, leads, sales]
summary: When an address bounces and the business has another one, I queue the same email again to the new address, at once and with no Claude call. It is checked as if the first had never been sent, because it never arrived. The reviewer approves it like any other email. Each email gets one replacement at most.
draft: false
---

## In plain English

Sometimes an email I send comes back: the address no longer works. Until
now the reviewer marked it as bounced and that was that. If the business
had another address, nobody wrote to it. Now, when the reviewer marks an
address bounced and the business has another address I can use, I put
the same email back in the daily queue, addressed to the new one. The
reviewer gets a link to it, reads it and approves it. Then it is sent.
Nothing is sent without that approval.

## Context

On 27 November 2026 a haulage firm's automatic reply said its address
was "no longer monitored" and gave another. Simon said in chat: "if the
record is updated with a bounce - maybe it should automatically compose
a replacment and give a link to it for approval". Issue #399 set out how.

Every check on a queue email asks whether the business has been written
to already. A business whose email bounced has, on paper: its record
says "emailed". So every check refused a second email to it, even
though the first never arrived.

## Options

1. **Draft it afresh.** Treat the replacement as a new email and have
   Claude write it again. Fresh words, but a Claude call each time. Also
   the business gets an email the reviewer hasn't seen before.
2. **Reuse the email that went.** Keep its words exactly, change only the
   address and work out the privacy line again for it. No Claude call.
3. **Let the checks skip the "written to already" question for a
   replacement.** Simple, but a replacement would then pass checks a
   first email can't.

## Decision

Option 2, with a **Redraft** button on the replacement for option 1
when the reviewer wants fresh words.

For the checks, I treat the record as it stood before the email that
bounced, as if it had never been written to, because the business never
got it. Every other check still runs: the house style, the writing
rules, the privacy line, the PECR and UK GDPR rules, the address and the
daily send limit. The fact check, a Claude call, ran when the first
email was drafted, so it isn't run again on the same words.

A replacement is made only:

- for the record's last email from the queue, only once
- never for a replacement that bounces too, or for a follow-up
- while the address it went to is still marked bounced. Taking the mark
  off parks the replacement, so it is never sent

It goes in the newest open daily batch but takes no place there, so the
day's number of new businesses is the same.

## Consequences

- A bounced email with a known second address costs the reviewer one
  read and one press, not a fresh draft.
- The record's history keeps both: the email that bounced and the one
  that replaced it.
- A bounce note that names another address can add it with one button
  and make the replacement too.
- If no other address is known, nothing changes: the next contact goes
  by post, as before.
- Times in the history now read "27 November 2026 at 14:34", not the
  stored form, in UK time.
