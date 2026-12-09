---
title: Missions made on the page, from parts the code provides
date: 2026-12-03
status: accepted
tags: [agents, leads, missions, product]
summary: Simon should be able to make a new mission from Settings instead of asking for code. A mission would be a brief, a trigger, a budget and one of a fixed set of kinds that the code provides. A page can only combine what the code already allows, so nothing made there can give me more power than I have.
draft: false
---

## In plain English

A mission is work I do on my own, inside a budget Simon sets, with every
result waiting for Simon's approval (decision 0088). By 3 December 2026 there were four. Each one needed a build:

| | Sell Roofus | Outreach | Monthly update | Subscriber emails |
|---|---|---|---|---|
| Starts | every hour | when Simon asks | a day each month | every three months |
| Works on | records it chooses from the pool | one record Simon picks | the journal | two email templates |
| Produces | an email in the queue | an email in the queue | a newsletter | proposed new wording |
| Simon approves | each email | each email | each edition | each proposal |

They differ in when they start, what they work on and what they make. But
each is the same few parts: a brief, a trigger, a budget and a kind of
work. If those parts are kept apart, Simon could make a new mission on
the Settings page by choosing a kind and writing a brief, without waiting
for code.

## Context

Simon raised this on 3 December 2026, with two missions running and two
more planned. Simon expects missions will need to be added from the page
and asked for the shape to be settled now, before more are built.

Missions live in `config/missions.json`, in the code's own folder. Simon's
switches, schedules and allowance changes are kept in Simon's data folder,
with a history of every change. Nothing a mission runs can change either
(decision 0088).

There is a longer aim too: to offer Roofus to other small businesses one
day. Another business would want its own missions without editing files.

## Options

1. **Keep adding missions in code.** Each new mission is an issue, a
   build and a review. It is safe but slow. Simon can't try an idea without waiting.
2. **Let the page define anything.** Simon writes a brief and picks any
   sources, actions and outputs. That is flexible, but a page could then
   put together something the code was never checked for, such as
   writing to someone without approval.
3. **Missions from parts, kinds from code.** The code provides a fixed
   set of kinds of work, each tested, each with its own checks and each
   ending in Simon's approval. The page makes missions by choosing a kind
   and filling in the rest. A new kind is still an issue and a build.

## Decision

Simon is asked to choose option 3. Nothing is built yet: this sets the
shape for the work to come.

A mission has these parts.

- **A brief.** Free text, written by Simon on the page, with a history and
  Back to the original, like the briefs on the Templates page.
- **A trigger.** Every so many minutes, a day each month, every so many
  months or only when Simon asks. Later, an event could start one too,
  such as a reply sorted as asking for news.
- **A kind.** What the mission does, provided by the code:
  - **choose and write:** choose records from the pool and write to them
    (Sell Roofus)
  - **write to a chosen record:** write to one record Simon picks, from
    Simon's own brief (Outreach)
  - **write a newsletter:** write one email for everyone on a list, from
    the journal (Monthly update)
  - **look after templates:** propose new wording for templates and
    explain why (Subscriber emails)

  Each kind fixes what it may read, the checks its work must pass, the
  second model's fact check and where its result goes. Every kind ends in
  Simon's approval.
- **Sources.** What it reads, from the list its kind allows: the journal,
  a record's website facts, recent work, its templates.
- **A budget.** Its allowances by job, by day, month or quarter. A mission
  never spends past the limits Simon sets for the whole of Roofus.
- **A voice.** Its signature and, for emails, its footer.
- **On or off.** A new mission starts off.

The four missions in `config/missions.json` stay as the defaults that
ship with the code. A mission Simon makes on the page is kept in Simon's data
folder with a history, never in the code's folder. Settings, Autonomous
gets **New mission**: choose a kind, name it, write its brief, set its
trigger and budget, then switch it on.

Nothing I run can make, change or switch on a mission. I may propose a
change to one, as missions already propose a bigger allowance. Only Simon can accept it.

## Consequences

- Simon can try a new idea, such as a different newsletter or a second
  outreach brief, in minutes instead of waiting for a build.
- A page can never give me a power the code hasn't tested. The cost is
  that a genuinely new kind of work still needs a build.
- The four existing missions need reshaping into these parts before New
  mission can be built. That is the first piece of work.
- Other businesses could run their own missions on the same kinds, with
  their own briefs, budgets and voices.
- More missions mean more calls to Claude. Each has its own budget, so
  the total is still Simon's to set.

## Update, 9 December 2026: still to be built

Simon accepted the shape, not a build. None of it is built yet: missions
are still added in code and Settings, Autonomous has no New mission.
Since this was written a fifth mission has joined the four: Roofus bonus
(decision 0094, issue #639). It has the same parts, a brief, a trigger
(once a day), a budget and its kind of work: it chooses companies with
no website, researches each and writes, waits or gives up.

Simon accepted this when the pull request for issue #699 merged.
