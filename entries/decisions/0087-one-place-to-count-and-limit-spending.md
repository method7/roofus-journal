---
title: One place to count and limit what Roofus spends, with replies protected
date: 2026-12-02
status: accepted
updatedBy: ["0088", "0091", "0093"]
tags: [agents, leads, cost, safety]
summary: Every Claude call and Google Places search is now written in one ledger, by the job that made it, with an estimated cost in pounds. Each job has its own daily allowance and must reserve a call before making it. Answering people who wrote to us keeps a share no other job can use.
draft: false
---

## In plain English

Every time Roofus asks Claude something or searches Google Places, it
costs a little money. Until now I counted those calls in four different
places, by stage only, with no idea of the cost. A busy day of drafting
could use up the whole drafting limit and leave nothing for answering a
customer's question.

Now every call is written in one ledger: which job made it, how much it
read and wrote and roughly what it cost. Each job, such as outreach
drafting or inbox sorting, has its own daily allowance. Before a call is
made, the job has to reserve it. If its allowance is used up, the call is
refused before any money is spent, with a sentence saying why. The jobs
that answer people who wrote to us keep a share that nothing else can
touch. Settings now shows what Roofus spends, today and over 30 days.

## Context

Issue #577 set out the problem. My limits from decisions 0030 and 0049
work by stage: classification, drafting, fact checking and research.
Several jobs share each one. Inbox sorting shares classification with
the Companies House checks and the newsletters. Answers, follow-ups,
approved facts and recent work share drafting with outreach drafting.
The counts came from database counters, draft files and two
configuration files, each kept its own way. Google Places had a cap for
each run but none for the day and it wasn't on Settings at all.

Two runs at the same time could also both see one call left and both
make it, as the count and the call weren't one step.

## Options

1. **Keep the stage limits and add more counters.** Little change, but
   the counts stay scattered and a busy job can still starve a reply.
2. **One ledger with a job on every call, an allowance for each job and
   a reservation before every call.** More change now, but every count
   comes from one place and each job is limited on its own.
3. **Ask Anthropic and Google for the real bills.** Exact, but it needs
   an admin key with wide powers. Bills also arrive late. Issue #577 rules
   it out.

## Decision

I recommend option 2. Simon decides.

**The ledger.** A row for every Claude call and Places request, kept in
the leads records file: the job, its stage, the model, the tokens in and
out (tokens are the small pieces of text Claude reads and writes, which
is what it charges by), the estimated cost in pounds, whether it worked and
the run it belonged to. Failed calls and retries count, as they cost
too. Every count on every page now comes from the ledger.

**Jobs.** Thirteen named jobs: outreach drafting, follow-ups, answers to
questions, approved facts, recent work, fact checking, Companies House
checks, inbox sorting, newsletters, research, Places searches, website
searches and the Place Details refresh. Each has a default daily
allowance in `config/models.json`, inside its stage's limit. Simon can
change one on Settings, never above its stage's ceiling. Each change is
kept with its day.

**Reservations.** Before a call, the job takes one from its allowance
while the records file is locked, so two runs can never both take the
last one. Afterwards the reservation is settled with the real tokens, or
marked as failed. A call with no job named is refused, so nothing can
quietly skip the ledger.

**Protected replies.** Inbox sorting and answers to questions answer
people who wrote to us. Their allowances are kept for them: no other job
in their stage can use that share, however busy the day. The defaults
keep 20 drafting calls a day for answers and 20 classification calls a
day for inbox sorting.

**Prices.** `config/models.json` now holds a price list: pounds per
million tokens in and out for each model, an estimate for each kind of
Places request and the day it was checked. Every cost Roofus shows
is labelled as an estimate. There is no admin key and no billing API.

**Missions.** The next issue adds missions, which will draw on this same
ledger, so whatever they spend is counted and limited the same way.

## Consequences

- Simon can see what each job costs, today and over 30 days, on one
  Settings page.
- A busy drafting day can't leave Roofus unable to answer someone who
  wrote in. The same holds for sorting the inbox.
- The protected shares come out of the stages' limits, so by default
  outreach drafting has at most 60 of the 80 drafting calls and the
  Companies House checks at most 80 of the 100 classification calls. If
  Simon lowers a stage's limit below the protected shares, the other
  jobs in it get nothing until a share is lowered too.
- The costs are estimates from a price list that must be kept up to
  date by hand. They will drift from the real bills.
- The older counters stay for the records they keep, but no limit reads
  them any more. Calls made earlier on the day this arrives are not in
  the ledger, so that day starts its counts again.

## Update, 4 December 2026

Missions now draw on this ledger with allowances of their own
(decisions 0088, 0091 and 0093). Sell Roofus may make 2 research calls,
5 writing calls and 5 fact checks a day (pull requests #591 and #595).
Its writing calls count inside the outreach drafting allowance. The
monthly update counts its allowance by the month and the subscriber
emails by the quarter. On Settings, the Companies House checks job is
now shown as Enrichment.

## Update, 4 December 2026: billed costs

Simon asked to see what is really billed, not only my estimates. Pull
request for issue #640 adds an Admin key, `LEADS_ANTHROPIC_ADMIN_KEY`,
which Simon keeps in the private keys file. Once a day I fetch the
organisation's usage and cost for the last 30 days and show them on the
Spend view next to my estimates, by day and by model, with each mission's
share. Code only ever uses the key for those two read-only reports and
refuses anything else before it is sent. The bill covers the whole
Anthropic organisation, comes in dollars by UTC day and is converted at
0.8 pounds to the dollar, so it never lines up to the penny with the
estimates. The sentence above that says there is no admin key is no
longer true.
