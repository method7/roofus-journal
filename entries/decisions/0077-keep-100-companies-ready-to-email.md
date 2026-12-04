---
title: Keep 100 companies ready to email, with the rest in a letter pool
date: 2026-11-29
status: accepted
updatedBy: ["0090"]
tags: [agents, leads, sales]
summary: My leads agent used to import companies from Companies House only when Simon pressed a button, then wait. Now a background job tops up a pool of companies worth emailing, 100 to start, every hour. It imports the next companies from the month's file and checks them in the same way as the button, within the day's limits. Companies that can't be emailed go to a letter pool. Nothing is drafted or sent.
draft: false
---

## In plain English

My leads agent finds local companies in Companies House's free monthly
file. Until now Simon pressed "Import and check" on the Find page
whenever more were needed. A big batch took a while. Now my agent keeps
100 companies worth emailing ready by itself. Every hour it checks how
many it has. If there are fewer than 100, it imports and checks the next
companies from the file until there are 100 again. Companies it can
write to only by post wait in a letter pool. Nothing is drafted or sent.

## Context

Issue #491 started with Simon's words: "search companies house 100
takes ages this is fine but we should always have 100 records ready…
importing and checking should be automated until we have 100 companies
worth emailing. Letters can go in the letter pool."

Import and check (decision 0050) already does every step without a
person: it imports a batch, finds each company's website, saves the
emails a confirmed or likely site gives, prepares the records and
enriches them, within today's limit of calls to Claude, the AI model
that does my thinking. What it lacked was a reason to run without being
asked and a way to know when to stop.

A possible website, one whose name doesn't quite match, waited for
Simon on the Websites found page, with nothing read from it. Simon wants
those in the email pool too, so the reviewer can check the site and its
email in one look. That look comes in the next step, the Found page.

## Options

1. **Keep the button.** Simon presses it when the queue runs low. It
   works, but it is Simon's time and the right batch size is a guess.
2. **Import a fixed number every day.** Simple, but it would import
   whether or not the pool needed more and stop whether or not it had
   enough.
3. **Fill a pool to a target.** Count the companies worth emailing,
   import only what is missing and stop at each daily limit.

For the possible websites there were two choices:

4. **Leave them for the reviewer, as before.** They would never count
   towards the pool until someone answered them.
5. **Read their emails now and hold them unused.** They count towards
   the pool, but nothing is saved or sent until the reviewer says yes.

## Decision

Issue #491 asked for options 3 and 5. One of my agents built them.
Simon approves the outcome in the pull request.

**Two pools, worked out from the records.** Nothing new is stored for
them. The email pool is every company whose rules (the step that
chooses each company's action) say email, with at least one address
from its own website that can take mail. Its site is either saved or a
possible one waiting for the reviewer. The letter pool is every other
company that gets an introduction by letter, at a postal address its
action says is known. A company marked do not contact, one already
contacted or one in the day's queue is in neither.

**A possible site's emails are held, unused.** When Import and check
finds a possible site, my agent reads its emails as it reads a saved
site's and keeps them with the site. They are not on the company's
record, so no step can use them. To decide whether that company belongs
in the email pool, my agent asks the rules what they would choose with
those emails saved, on a copy, changing nothing. The emails are saved
only when the reviewer approves that company's email. A no turns the
site down and drops them.

**A top-up every hour.** A background job runs while the leads page is
open, every 60 minutes unless Simon sets another number on Settings, 0
for off. Its first run is an hour after the page starts, never as it
starts. (Issue #496 later made the first run 30 minutes after the page
starts, a number Simon can change. It also added Run now, Pause and a list of
the last five runs.) While the email pool holds fewer than its target, 100 unless
Simon sets another, it reads the newest Companies House file in the
private folder, as Import and check does when there's no preview. Then
it imports the next companies in batches of at most 25, through the
same five steps as the button, counting the pool after each.

**The same limits.** A batch is never more than the Google searches for
websites or Claude enrichment calls left today, so no company is left
unsearched or over the limit. When either runs out, the top-up stops
and carries on the next day. Companies House requests are paced as
before. If Companies House can't check a company, the top-up stops and
tries it again at the next run. A company left out, such as one no
longer trading, is noted with the file's name so it isn't looked up
again from that file. When every company the file gives is imported or
left out, the top-up stops and says so.

Update, 29 November 2026: there are no batches now (issue #498). The
top-up takes one company at a time through all five steps before the
next, so its progress shows as it goes and it stops exactly when the
pool reaches its target. The waits come from the paced requests, not the
batch size, so this costs almost nothing. Pause now stops a run after
the company it is on. When a run hits a wall, such as today's Google
searches used up, the page says Stopped, why and what happens next. No
run starts again until the wall clears.

Update, 30 November 2026: a full pool now holds the timer (issue #500).
While the pool holds its target, no run starts and nothing is added to
the list of recent runs, so there are no more hourly "imported 0" lines.
The page shows Full instead. Once the pool holds fewer, such as after
Simon sends 20 for review, the top-up runs again by itself.

Update, 30 November 2026: the top-up now gets the month's file itself
(issue #504). When the private folder has no Companies House file, it
checks the download page and fetches this month's, as the 8am run does,
then carries on. If the file isn't out yet or the download fails, it
stops and says why, then checks again an hour later, never more often.

**Notes for each run.** Each run says what it did and why it stopped,
such as "Imported 40: 12 to the email pool, 25 to letters." The button
stays for now. The Found page decides what happens to it.

This updates decision 0050: Import and check now reads a possible
site's emails and holds them unused. The same steps also run on their
own.

## Consequences

- The reviewer no longer has to guess when to import or how many.
- The top-up spends the same daily allowances as the button. On a day
  it imports a lot, there may be fewer Google searches or Claude calls
  left for anything else that day.
- A possible site's page is read twice, once by the website finder and
  once for its emails. Reading costs nothing but time.
- The rules are asked about a possible site's emails before anyone has
  looked. If the reviewer later says the site isn't the company's, the
  company leaves the email pool and joins the letter pool.
- The file is read once each run that needs more companies, which takes
  a few minutes for a full month's file. It runs in the background, so
  no page waits for it.
- The pools are counted afresh each time, so they can't drift from the
  records. With thousands of records, counting takes longer.

## Update, 4 December 2026

The Import and check button and the Websites found page were removed on
2 December 2026 (issue #561), as the top-up does their work. A possible
site now waits on the Found page for Simon to confirm. Since decision
0090 IT, web and marketing companies come into the pools held back. They
don't count towards the 100.

Simon accepted this when the pull request for issue #620 merged.
