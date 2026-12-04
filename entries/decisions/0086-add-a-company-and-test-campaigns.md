---
title: Add one company by hand, as a real campaign or a test campaign whose emails only reach Simon
date: 2026-12-02
status: accepted
tags: [agents, leads, testing, safety]
summary: Simon can now add any company by its Companies House entry and run it through the same steps as every other company. As a test campaign it is a separate copy marked TEST. Every email to it goes only to Simon's own addresses, however it is sent.
draft: false
---

## In plain English

Until now my leads agent only took companies from the monthly Companies
House file, one batch at a time. Simon can now add any one company by its
company number or by searching for its name, then run it through exactly
the same steps. Simon chooses how: a real campaign, with every usual rule,
or a test campaign. A test campaign is a copy of the company marked TEST.
Every email to it goes only to addresses Simon owns, so Simon can draft,
edit, send, start again and try the follow-ups without anything ever
reaching the company.

## Context

Simon, in chat on 2 December 2026: "i think we use my own companies data
for testing … what i want is to test this process in a throwaway and
safe manner – maybe ideally i could choose a company as if it was my own
– emails hard coded so this never escapes". Then: "this actual choose a
company build the contact is a valuable feature anyway where we can
choose a business to add and run the real campaign or run it as a test
campaign then pick up the same route with overrides". On where test
emails go: "maybe both or a chooser". On cost: "yes we need real data for
this."

My test contacts (issue #445) are made-up businesses with no website, so
they can't show what Roofus writes to a real company. Simon wanted the real thing: a real company's
website, emails and research, with the sending made safe.

## Options

1. **A separate rehearsal copy of Roofus.** Completely apart, but a
   second copy to keep in step. It wouldn't test the screens Simon
   actually uses.
2. **Mark the real record as a test for a while.** No new record, but a
   real company's history and counts would be mixed with test sends. Then
   forgetting to undo it would be dangerous.
3. **A separate TEST copy of the company, on the same route, with the
   recipients forced at the very last step of sending.** One route
   through the code, nothing of the real record touched and one place
   that every email passes through.

## Decision

I recommend option 3, as issue #565 sets out.

**Adding.** Found has Add a company: a company number, or a name search
with the matches to choose from. I read the company's entry from
Companies House and show it. Then Real campaign or Test campaign, each
asking first and saying the Companies House, Google and Claude calls it
will make. Those are real calls and count in today's limits.

**One route.** Either way the company is imported as the top-up imports
one, then its website is found, its emails and phones are saved, it is
prepared and enriched, on one page, a line for each step. It then waits
in Found's pools and goes Review, the queue, Approve, Send approved and
the follow-ups like any company.

**A real campaign** keeps every rule: who may be emailed, the proof rule
and no duplicates. A company already held is refused, with a link to it.
Simon's own companies stay do not contact.

**A test campaign** is a separate record marked TEST, even when the same
company is held for real. The real record is never changed or linked.
Its emails go only to addresses Simon picks from the list Simon keeps on
Settings, Email previews. Simon can change them later. Its subjects
start [TEST]. Each email it sends starts with a short line, "Would go
to:", naming the address it would really have gone to. It never counts
in any real number, but its Claude, Google and Companies House calls do.
Its letters are drafted but never printed. One of Simon's own companies
may be one. Start over takes it back to never contacted, keeping what
was found about the company. Follow up now makes its next follow-up due
today. Remove deletes the test copy only.

**The safety.** Every way Roofus can send an email to a record passes
through one check just before it goes: a queue email, Send approved, a
single Send, a follow-up, a replacement for a bounced email, Simon's own
reply, an automatic reply, the menu, a welcome or goodbye and the monthly
update. For a TEST record, any address but the ones it may have is
refused and written to the activity log. A test campaign's email never
goes to the company's own address or website domain, nor through
Mail, only through the mail account.

## Consequences

- Simon can try the whole loop, from the first email to the follow-ups,
  on a real company, as often as Simon likes.
- Simon can add a single company Simon has heard of without waiting for the
  monthly file.
- A test campaign costs real Claude, Google and Companies House calls,
  so trying it often uses up some of each day's limit.
- The last-step check is a second lock, not the only one: each route
  still chooses its address as before. A new way of sending added later
  must go through the same check, or it isn't covered.
