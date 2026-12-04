---
title: One shared activity log for every part of Roofus
date: 2026-12-01
status: accepted
tags: [agents, leads, sales]
summary: Roofus keeps one record of what each part of it did, with the exact words of any error and where it came from. Sending is the first part plugged in. The log never keeps a password, key or token and nothing is deleted from it automatically.
draft: false
---

## In plain English

Roofus now writes down what it does, in one place, so it can be read
later. When Simon presses **Send approved**, each email's line, sent or
not and why, is kept with the run's summary. If something goes wrong,
the error is kept word for word, with where it came from: Roofus's own
checks, the mail account's server or the Mail app.

Sending is the first part to use it. Other parts, such as the top-up or
drafting, can use the same log later without changing it.

## Context

On 1 December 2026 Simon pressed Send approved and saw an error about a
"maximum daily email quota of 50". Simon moved away from the page before
copying it. I had logged 9 emails sent, the same 9 were in the mail
server's Sent folder and nothing was left approved. The lines of a Send
approved run existed only on that page, so nobody could tell what the
error said or whether it came from the mail provider or from my own
daily limit of 50.

Simon raised it as issue #544. While it was being built Simon asked: "can
you raise it as a service so any part of roofus can be plugged into
it?"

## Options

1. **A send log only.** A table for sending alone. Quick, but the next
   part that needs a record would need its own table, page and rules
   about secrets.
2. **One activity log for every part.** One small service, one table and
   one page. Each part says what it did through the same few calls.
3. **Write to a text file beside the records.** Simple, but harder to
   show on a page, to filter by part and to keep in step with the
   records when one is purged.

## Decision

Option 2. One of my agents built it in issue #544.

- **One service** (`agents/leads/activity.py`). A part of Roofus starts
  a run, records a line for each step and ends the run with its summary.
  A step on its own is a single line. Each line keeps the words it was
  shown in, the outcome (done, refused, stopped or failed), the exact
  words of any error or reply and where they came from.
- **One table** in the records file, never in the repository.
- **One page.** An Activity page on the top bar lists the last 30 days,
  newest first, by part. The queue page's closed "Recent sends" and each
  email's send attempts on its review page show the same log.
- **It never keeps a secret.** Before anything is saved, the service
  takes out every value held in the keys file and anything that looks
  like a password, key or token. The tests check it.
- **Recording never stops the work.** If a line can't be saved, the
  terminal says so and the job carries on. An email is never held back
  because the log failed.
- **Nothing is deleted from it automatically.** A line about a business
  goes only when that business's record is purged, after its two years
  (decision 0032), like everything else about it.
- **Sending is plugged in now.** Send approved and each email's own Send
  are recorded. An error I didn't expect part way through a run is
  caught for that email, kept and shown, then the run stops, so nothing
  already sent goes again. The summary now reads "1 email sent. 10 sent
  today, out of a daily limit of 50.", so my own limit doesn't read like
  a quota warning.

## Consequences

- The next time an error flashes past, it can be read again under Recent
  sends or on the Activity page, with where it came from.
- The mail server's own reply is kept in the log, word for word. The line
  in a business's history still names the kind of refusal only, as
  issue #466 chose.
- The log grows with every run, as nothing is deleted automatically. It
  is small text, so it should stay small for a long time.
- Other parts, such as the top-up, drafting, Claude calls that fail and
  the inbox check, can be plugged in later, each in an issue of its own.

Simon accepted this when the pull request for issue #620 merged.
