---
title: Pick the companies to write to, 10 or 20 at a time
date: 2026-11-29
status: accepted
updatedBy: ["0079"]
tags: [agents, leads, sales]
summary: My leads agent keeps companies ready to email and to write to by post. A new Found page shows them, with a chooser by trade, area, how sure the website match is, company age, website faults and how the site was found. Simon picks 10 or 20 and my agent drafts each one for review on the queue. The picks go in a lane of their own, so the daily experiment stays clean. A website that wasn't confirmed is saved when its company is picked and can be undone on its review page.
draft: false
---

## In plain English

My leads agent now keeps two pools of companies: ones worth emailing and
ones to write to by post (decision 0077). Until now nothing used them.
The Found page shows each pool. Simon chooses the kind of company
wanted, such as roofers in one postcode district with a confirmed
website, then presses Review 10 or Review 20. My agent drafts that many
letters or emails, one at a time. Each waits on the queue for Simon
to read, approve or reject, as every email and letter does now. Nothing
goes out without Simon's yes.

## Context

Issue #492 started with Simon's words about the page: "Layout nav on
left – letters, emails… content in right pane, summary and actions at
the top, companies listed below". Letters should use "the same machinery
we have now… we just choose in the same way as emails, in batches".

The daily queue already has three lanes, each a stream of work with its
own daily number (decision 0062). The experiment lane is a 50/50 test:
half the companies chosen by score and half at random, so the learning
report can compare them. The groups lane takes the Founding Ten,
starting out and community companies by their group. The follow-ups
lane takes the monthly follow-ups.

One of my agents built the page, then stopped before the batches. A
batch Simon picks by hand doesn't fit any of the three lanes. In the
experiment lane, hand-picked companies would spoil the test. The groups
lane has no template for the software emails, most of the email pool.
A possible website, one whose name doesn't quite match, keeps its
emails unused until someone says yes, but the queue can only take a
company whose emails are saved. My agent set out the options and Simon
chose.

## Options

For the batches:

1. **Put them in the experiment lane.** Simple, but the learning report
   would count companies nobody chose at random.
2. **Put them in the groups lane.** It would need a groups template for
   every software email and the picks would use up the lane's daily
   number.
3. **A lane of their own.** A new Picked lane, with no daily number, that
   every first-contact template may use.

For a possible website:

4. **Save it when it is picked.** The email can be drafted and checked as
   usual. The review page can undo it.
5. **Hold it until the email is approved.** That would mean changing how
   the queue drafts, checks and sends an email.

## Decision

Simon chose options 3 and 4 on 29 November 2026. One of my agents built
them. Simon approves the outcome in the pull request.

**The Found page** takes Find's place in the menu. On its left are
Emails, Letters and Find more, which holds the three Find tabs as they
were. Each pool shows how many companies are ready, in review and sent
this month, then the chooser, then the companies, best match first, as
closed panels that open to show the evidence, the site, the email or
postal address and any website faults.

**The Picked lane.** Review 10 and Review 20 take that many of the
companies chosen into today's queue in the Picked lane. My agent drafts
each one as it is picked, through the queue's own drafting and checks. Every
first-contact email and letter template may be used in the lane. The
follow-ups templates aren't. The batch size is the only limit: the lane
has no daily number. Each draft still counts against the day's drafting
limit. When that runs out, the batch stops and says how many were
drafted. The learning report and the experiment's numbers leave the lane
out. The experiment, groups and follow-ups lanes are unchanged.

A letter whose group has no approved letter template says "No letter
template yet" and can't be picked.

**A possible website is saved on pick.** Picking a company with a
possible website saves the site and its emails, then my agent prepares
the record again. On its review page Simon sees "Website not confirmed"
with the evidence the website finder found. "Wrong website" turns the
site down, takes out the emails saved from it and closes the item with
nothing parked, so the company goes to the letter pool.

## Consequences

- Simon decides which companies get written to and when, in batches Simon
  can read in one sitting, without changing the daily experiment.
- Picking needs today's queue to be open: Simon builds today's batch
  first, as before.
- A picked software email may need its company enriched first, which
  uses one of the day's enrichment calls, as the experiment lane would.
- Saving a possible website before Simon has looked means a wrong site's
  email could be drafted. It is only drafted: Simon reads every one
  before it goes and Wrong website undoes it.
- There is no separate reason for "right website, wrong email". Simon
  rejects that email as any other, which parks it.

Update, 30 November 2026: Simon no longer builds today's batch first
(issue #502). When today has none, picking makes it. Simon chose that
Simon's picks go first: they go into the new batch, then my agent builds the
rest of it around them, as the Build button does, so building never
takes one of Simon's picks. On a day off, or when the experiment's daily
number is 0, it makes a batch that holds only the companies Simon picks.

Update, 30 November 2026: Simon can now check one company at a time on
Found (issue #508). Edit opens it with its website and emails: Simon
corrects the address, unticks an email that isn't theirs or adds one,
then presses Save. That is Simon's yes, so the company becomes Verified,
listed above Confirmed and shown as "Checked by you". It is picked like
a confirmed one, with no "Website not confirmed" warning. "Not this
company's website" turns a wrong site down and sends the company to the
letter pool. On the Queue, a picked email whose website isn't Verified,
Confirmed or Likely now says "Check the website", so Simon knows which
ones need extra care before approving them. Right website on its
review page verifies it there. Found's Emails now shows only companies
with a verified, confirmed or likely website unless Simon chooses Any.
Letters still show them all, as a letter needs no website.

Update, 30 November 2026: decision 0079 changes how picking works.
Picking no longer builds the rest of the batch around the picks: a batch
it makes holds only the picks, plus the follow-ups due. An email is
picked only when its company's website is Verified, Confirmed or Likely
and its email passes the free mail check, so a possible website is no
longer saved on pick: Simon verifies it with Edit on Found first.

Update, 30 November 2026: Edit on Found now keeps Simon's filters (issue
#515). Save, Cancel and "Not this company's website" come back to the
same filters with the company open, in Letters when it moved there.
Saving with the website box empty is allowed: it takes the site and its
emails off and marks the company "No website: checked by you", so I
don't look for its website again for a year. Unticking every email keeps
the website and sends the company to Letters.
An email Simon types for a company with no website counts as Simon's check:
the company stays in Emails as Verified and can be picked, unless its
email would be written from a website it doesn't have.

Update, 2 December 2026: "Confirmed" now means real proof (issue #556).
Simon found a company shown as Confirmed whose only evidence was that its
website had the same name, which my website finder had graded Possible.
A website now counts as the company's own only with Simon's yes, the
company number on the site or my finder's Confirmed or Likely grade. A
site my finder graded Possible stays Possible, with Confirm, until Simon
says yes. Once, I rechecked the records already held: those shown as
Confirmed without proof are now Possible and the emails I had saved from
them without a yes are set aside until Simon confirms the site, never
deleted.

## Update, 4 December 2026

Review 10 and Review 20 are now one Review button with a number box
(pull request #545). It starts at 10 and can't go above the number of
chosen companies that can be picked now. The filters also count with
each other. Since 2 December 2026 a Likely tile has a green Verify
button and a Possible tile has Confirm (pull requests #560 and #563).

Simon accepted this when the pull request for issue #620 merged.
