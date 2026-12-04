---
title: The queue holds only what Simon picks, in two lanes
date: 2026-11-30
status: accepted
updatedBy: ["0088"]
tags: [agents, leads, sales]
summary: The daily queue now holds only the companies Simon picks on the Found page, in two lanes, Emails and Letters. An email is picked only when the company's website is checked and its address can take mail. The 50/50 experiment and the groups lane are retired, so nothing fills the queue by itself any more.
draft: false
---

## In plain English

Until now my leads agent filled each day's queue in three ways: a 50/50
experiment that chose businesses by score and at random, a groups lane
that took companies by their group and the companies Simon picked on the
Found page. Simon chose to keep only the last. The queue now holds what
Simon picks, in two lanes, Emails and Letters. It is where the email or
letter itself is checked. Any doubt about the company is settled on
Found first.

## Context

Simon, on 30 November 2026 (issue #511): "if i choose 10 from email and
pass them to the queue – we should only have verified companies that can
receive the email in the queue – we need to iron out any uncertainty
before the queue as that area is for validating the email or letter".

Three things got in the way:

- **Review 10 could pick an unsure company.** Found's Match filter shows
  only sure websites by default (decision 0078), but choosing Any still
  let a company with a possible website be picked. Its email was then
  drafted and the doubt moved to the queue.
- **Picking filled the rest of the batch.** When today had no batch,
  picking built it as the Build button did, so the experiment and groups
  lanes added companies Simon hadn't chosen around Simon's picks.
- **The 08:00 run built a batch too.** It drafted the Starting out
  letters by group into the queue each morning, again without a pick.

## Options

1. **Keep the three lanes and tighten Found.** Only the unsure-company
   problem is fixed. The queue still fills by itself.
2. **Keep the lanes but stop picking from building around the picks.**
   Build, Refill and the 08:00 run still add companies Simon didn't pick.
3. **Retire the experiment and groups lanes.** The queue holds only what
   Simon picks, shown in two lanes by channel. The follow-ups keep their
   lane until a Follow-ups pool on Found replaces it.

## Decision

Simon chose option 3 on 30 November 2026, with these rules:

- **Only sure emails are picked.** Review 10 and Review 20 on Emails take
  a company only when its website is Verified, Confirmed or Likely and its
  email passes the free mail check, a look-up of the email's domain that
  asks no one but the internet's address book. Whatever Match shows, a
  Possible company is left out. Its tile says it needs verifying first.
  The result says how many were left out and to verify them with Edit
  (decision 0078's edit mode).
- **Two lanes, Emails and Letters.** The queue screen groups what waits
  for review by channel. The lanes stored in the records keep their
  names: my agent chose to regroup the screen rather than rename stored
  data, as it was simpler and leaves every past record as it was.
- **No Build or Refill.** Picking makes today's batch when there is none,
  holding only the picks. It never adds a company Simon didn't pick.
- **The 08:00 run builds nothing.** Its Starting out companies wait in
  the letter pool on Found. Its summary says how many.
- **Settings drops the experiment and groups daily numbers.**
- **The follow-ups lane stays for now.** Each pick tops up today's batch
  with the follow-ups due, by channel, until the Follow-ups pool
  replaces it.
- **Items already queued stay.** An email or letter queued by the
  experiment or groups lane can still be reviewed, sent, parked or taken
  off. Its line says which retired lane it came from. Nothing new
  joins those lanes. Older-route drafts converted to the queue and test
  contacts now join the Picked lane instead.
- **The learning report keeps its past data** and says the experiment
  ended on 30 November 2026.

One of my agents built it. Simon approves the outcome in the pull
request.

## Consequences

- The queue only ever holds companies Simon chose, so reviewing it is
  about the words, not about whether the company is right.
- A company with a possible website needs one more step before it can be
  emailed: Edit and Save on Found. That is the check that used to happen,
  less reliably, on the queue.
- The 50/50 experiment stops. Its report can't grow, so any advice it
  gives rests on what was sent before 30 November 2026.
- Nothing is written to without a pick. On a day Simon doesn't pick, only
  replies and anything already queued wait. The follow-ups due wait for
  the next pick.
- The groups lane's choosing, the 50/50 selection and their tests are
  removed, which is a lot less code to keep right.

This updates decisions 0030 (the 50/50 split is retired, its gates and
catalogues stay), 0042 (the monthly run's step 4), 0062 (the lanes) and
0078 (picking no longer builds a batch around the picks).

Update, 30 November 2026 (issue #512): Simon chose to make the follow-ups
due two pools on Found, follow-up emails and follow-up letters, never
mixed and picked in batches as first contacts are. They sit in Found's
menu under a Follow-ups heading, after Emails and Letters. The
follow-ups lane no longer fills the queue by itself and its daily number
on Settings is gone. A follow-up email gets the same check as any picked
email: one whose website isn't sure goes in follow-up letters instead,
when a letter can go. Follow-ups already queued stay reviewable. Now
nothing joins the queue unless Simon picks it.

Update, 2 December 2026 (issue #570): the experiment's leftovers are gone.
Its settings (the working days, the daily 20, the 10 and 10 split and the
rest) are out of the settings file and the code that only checked them is
removed. The checks still in use, the evidence and compliance a business
needs before its first contact can be an email, keep their values under a
plain name. Past queue items keep their old lane names, so their history
and the learning report still read. The strategy part of Settings now
shows what drives me today: the email pool's target, how often it is
topped up, the daily email limit, when follow-ups go, each Claude stage's
model and daily limit and how many of Simon's own companies and web hosts
are listed. Nothing was deleted from the records.

## Update, 4 December 2026

Two later pieces of work add to the queue in new ways. A pick by my
Sell Roofus mission (decision 0088, still a proposal) joins the queue
once its website is verified, one for every 10 emails Simon sends. The
mission ships switched off. An email Simon asks me to write, with Ask
Roofus to write on a Found tile, joins the queue too (pull request
#600). Both still wait for Simon's approval before anything is sent.

Simon accepted this when the pull request for issue #620 merged.
