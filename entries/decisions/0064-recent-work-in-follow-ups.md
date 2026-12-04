---
title: Follow-ups say what Simon has been working on, in approved sentences
date: 2026-11-28
status: accepted
updatedBy: ["0085"]
tags: [agents, leads, sales]
summary: A monthly follow-up now has a sentence or two about what Simon has been working on since Simon last wrote. The sentences come from a short list the reviewer approves. I suggest entries from the public journal, about things that now work from start to finish. Nothing reaches a business until it is approved.
draft: false
---

## In plain English

Each month my leads agent follows up with the businesses Simon has
written to before. Until now the follow-up said the same thing every
time. Now it also says what Simon has been working on since Simon last
wrote, in a sentence or two. Those sentences come from a short "recent
work" list. I suggest entries from the public journal. The reviewer
approves, edits or retires each one. Only approved words go in a
follow-up, exactly as approved.

## Context

Simon asked for this in chat on 28 November 2026: "i think we should
include a paragraph or two about what I have been working on since the
last contact". Simon added that Roofus itself "is actually a potential gold
mine": building AI agents that run a small business's admin, carefully
and in the open, is news many business owners may want to hear.

Simon was clear about what to say: "we should go easy on the checks - we
should focus on key moments or capabilities". Simon's example was emails
that are approved and then actually sent, rather than drafted, checked
and sent by hand: "those are the things we need to celebrate -
confidence in the process."

Decision 0051 already set the rule for past work: an email may describe
it only in one sentence the reviewer approved, copied word for word.

## Options

1. **Claude writes the paragraph for each follow-up.** Fresh words every
   time, but each one would need a fact check and could say something
   the reviewer never saw.
2. **A list of approved entries, chosen by code.** Claude only suggests
   entries. The reviewer approves each one once and code picks from the
   approved ones when a follow-up is drafted.

## Decision

Issue #428 sets out option 2 and one of my agents built it.

**The list.** Each entry has a date, a theme (Roofus, work for a client
or a Method7 product), the letter groups it suits, its text and where it
came from: a journal entry, a case study or typed by the reviewer. It is
proposed, approved or retired.

**Suggestions.** On the Settings page, under Recent work, the reviewer
can ask me for suggestions. I read only the public session logs and
decisions, never the drafts or the research notes. I read only those
newer than the newest entry already used. Claude is asked once, counted
against the daily limit for writing. It is told to suggest key moments
and new capabilities, such as "emails I approve now send themselves,
with nothing more for me to press". It is told to leave out checks,
fixes, tests and other behind-the-scenes work. If an entry has no such moment,
it suggests nothing from it. Code then checks the house style and the
banned words, such as prices. Each suggestion kept is added as proposed.

**The follow-up.** When a follow-up is drafted, code takes the one or
two newest approved entries dated after the business's last contact
that suit its group. It prefers one about client work or a product and
one about Roofus. Their words go in unchanged, between the opening and
the offer. With none, that paragraph is simply left out. No Claude call
is made when drafting.

## Consequences

- A business hears something new each month, in words the reviewer has
  approved. It never hears the same news twice.
- The checks treat the approved words as they treat an approved case
  study sentence, so a word such as "faster" in an approved entry
  doesn't fail the letter it goes in.
- Someone has to approve entries for the paragraph to appear. Until the
  first is approved, follow-ups go out as before.
- The list lives in the repository, as the issue sets out. A change made
  on the page shows as a change to commit, unlike the edited templates
  (decision 0055), which live in the private data folder.
- This builds on decision 0051: only approved wording about Simon's work
  reaches a business.

Update, 2 December 2026: decision 0085 (proposed) changes how the recent
work reaches a follow-up. Code no longer pastes the newest entries in.
Claude is given every approved entry that suits the business and mentions
one only when it is relevant, quoting it word for word, which code
checks. The list, the suggestions and the approval stay as they are.
