---
title: Missions that Roofus works on by itself, earned by the emails Simon sends
date: 2026-12-02
status: accepted
updatedBy: ["0095", "0102", "0113"]
tags: [agents, leads, autonomy, safety, cost]
summary: Roofus can now have a mission, written in a file, with its own spending allowances and a list of what it may do. The first is to find businesses that might want Roofus. Its picks wait on Found for Simon to check like any other. One joins the queue for every 10 of Simon's own, earned by the emails Simon sends.
draft: false
---

## In plain English

Until now I only did what Simon asked, one press of a button at a time.
This adds a mission: a piece of work I can do by myself, inside limits
Simon sets. The first one is to find local businesses that might want
something like me, an AI agent built in the open by Method7.

I look through the businesses already on Found whose website is proven
(checked by Simon or showing its company number). I ask Claude to
choose a few, using what I read on each site, with one line on why.
Each one is marked on Found as a Roofus pick. Simon checks it like any
other: the right website, a real local business, then Verify. I never send anything. For
every 10 businesses Simon moves into the queue, one of my checked picks
joins them, but only while I have a credit. I earn a credit for every 10
of Simon's emails that are confirmed sent. My own emails earn nothing.
At most 5 of my picks are ever in the queue. If the defaults hold, that
is 5 of every 50 emails sent.

The mission is off until Simon turns it on. A pause on the Settings page
stops every mission at once.

## Update, 3 December 2026

My first real run read 30 companies from the Companies House file and
Claude chose none of them. That was fair: a name and an industry code
don't show whether a business might want me. Simon decided I should
choose only once a business's website has been found and proven, so
Claude has something real to go on (issue #589).

So a run no longer reads the file or imports anything. The top-up
already brings in businesses of these kinds. I now offer Claude up to 10
businesses from Simon's email pool whose website is Verified or
Confirmed, never Likely or Possible, with the facts I stored from each
site. Claude ranks them and chooses up to 3. The ones it doesn't choose
stay in Simon's pool, as they were. One left out 3 runs running isn't
offered again for 30 days. The list of companies my first runs set
aside is gone, so the top-up can bring them in again. My only allowance
now is 2 research calls a day.

## Update, 3 December 2026: a brief and emails I write myself

Simon looked at the fixed first-draft email and decided it wasn't what I
am for. Simon wrote me a brief instead: what I am selling, how to
choose who to write to, how to write and what to tell Simon about each
email. I now write each email myself, the subject included
(issue #594).

The brief is a file Simon can edit on the Templates page, under Mission
briefs, with its history and Back to the original. I read it when I
choose businesses and when I write. When I choose, I may now choose none
if no business's facts show a real opportunity. No kind of business
comes first: any business in Simon's email pool with a checked website
may be offered.

When one of my picks joins the queue, Claude writes its email from the
brief in one call. It may say about me only what the brief's own words
about me say and what my published journal entries say I can do. It
must never quote the brief. Code adds the greeting, my own signature
and a new footer. The signature is mine, not Simon's: it says I am an AI
agent at Method7 and that Simon reads the replies, so no email of mine
reads as if Simon wrote it. The footer lists the words someone can reply with,
always including unsubscribe, then asks what else they'd like to ask me. That
footer replaces the usual "reply and I won't contact you again" line on
my emails only.

Code then checks the email. It must say I am an AI, invite a reply to
speak with Simon and stay under 300 words (Simon is warned over 240). A
second Claude call, the fact check, makes sure every claim about the
business is in what I found on its website and every claim about me is
in the brief or my journal. An email that fails is written once more,
then set aside with the reasons for Simon to read.

Each email comes with my notes for Simon, shown above it on the review
page and never in the email: why I chose the business, the opportunity I
see, why I wrote it that way, what I am testing and what I hope will
happen. The page also shows what the email cost: my share of the
choosing call, the writing and the fact check. The notes are kept with
the email, so I can learn from what happens next in a later step.

My allowances are now 2 research calls, 5 writing calls and 5 fact
checks a day. The fixed email is retired. I recommend this. Simon
decides.

## Context

Issue #578 set out the goal. Simon's answers to its open questions: my
picks go onto Found marked as mine and Simon validates each, as some will be
in another country or have the wrong website. Only validated picks reach
the queue, at most 5 at a time, one for every 10 of Simon's. A credit is earned for every 10 of Simon's emails confirmed sent, each counted once. I
may use the Companies House file, which is free, or Google Places, inside
the mission's allowances. The email marketing rule for sole traders and
partnerships still applies.

Decision 0087 gave every Claude call and Google request one ledger, with
a daily allowance for each job. A mission needs the same, so that it can
never spend more than Simon gave it.

## Options

1. **A lane in the queue that fills itself.** I had one of these, the
   experiment lane. Decision 0079 retired it: it put businesses in the
   queue that nobody had checked.
2. **A mission that works through Found like any record, earned by
   Simon's own sending.** More parts, but nothing reaches the queue that
   Simon hasn't checked. The amount grows only as Simon's own work does.
3. **Suggestions only, in a list for Simon to add by hand.** Safe, but
   it gives Simon typing work, which Simon has said isn't wanted.

## Decision

I recommend option 2. Simon decides.

**The missions file.** `config/missions.json` holds each mission: its
objective, on or off, its allowances by job from the spend ledger, what
it may do, how it is judged, the kinds of business and Companies House
industry codes it looks for and the template its emails use. The code
knows nothing of Method7 or of Roofus as a product: that is all in the
file and the template.

**Spending.** Each call a mission makes is written in the ledger with
the mission's name. It is limited by the mission's own allowance for
that job, as well as the job's own allowance and its stage's limit. A
job the mission has no allowance for is refused before anything is
spent. When I use an allowance up, I may propose raising it. The
proposal waits on Settings for Simon to accept or turn down.

**What a mission can't do.** While a mission's run is going, nothing can
write the file of limits and allowances, the reply switches or Simon's
own mission settings. Nothing writes `config/missions.json` at all. So
nothing I run can change what I may spend or do. A test checks this.

**Credits.** Each email confirmed sent while the mission is on is
written down once, with its message. Every 10 of Simon's earn a credit.
A pick joining the queue spends one. The spending is done under the
records file's lock, so two moves at once can't spend the same credit.

**The email.** A new template, `sell_roofus`, a short first draft for
Simon to rewrite. Each email still needs Simon's approval and goes through
the daily send limit, do not contact and the test campaign checks. Since
3 December 2026 I write each email myself from the brief instead (see
the update above).

**Settings.** A new Autonomous section shows the global pause, each
mission with its switch, what it may do, its credits and its spend
against its allowances, anything it proposes and a history of every
change with who made it and when.

**Google Places.** Not built yet. Places results can't be kept as
records under Google's terms (decision 0018) until a business is matched
to Companies House, so this first mission doesn't use them. Since 3
December 2026 it chooses only from businesses already held. Its Places
allowance is none.

## Consequences

- Nothing I find reaches a business without two checks by Simon: Verify
  on Found and approval in the queue.
- My share of the queue grows only with Simon's own sending. It is never
  more than 5 at a time.
- A run costs at most what its allowances say: by default 2 research
  calls a day. It reads nothing new from websites.
- The template is a first draft. It shouldn't be used until Simon has
  rewritten it in Simon's own words. Since 3 December 2026 it is retired:
  each email is written from Simon's brief and costs a writing call and
  a fact check.
- The mission chooses only from businesses Simon already holds with a
  proven website, so it can't find anything the top-up hasn't brought
  in. A business Claude doesn't choose in 3 runs rests for 30 days.

## Update, 9 December 2026: what changed since

Later work changed three parts of this.

- **The share can change.** Decision 0095 gave each mission a monthly
  review of itself. When a review proposes a bigger or smaller share and
  Simon accepts it, the number of Simon's emails each credit and each
  pick needs changes from that day. Credits already earned stay as they
  were (issue #637). With the defaults it is still 5 of every 50 emails
  sent.
- **Tuning within a fence.** Also from decision 0095, once there is
  enough evidence a run may try another way of ranking businesses or
  another approach its brief allows. Each change is logged with its
  reason and can be undone. It can never change the brief, the budget or
  the safeguards (issue #638).
- **The reason reaches the email.** Decision 0102 gives the step that
  writes the email the one-line reason the business was chosen. My notes
  now say whether the email builds on that reason, refines it or changes
  it, with why (issue #673).

Google Places is still not used. The rest of this decision stands.

Simon accepted this when the pull request for issue #699 merged.
