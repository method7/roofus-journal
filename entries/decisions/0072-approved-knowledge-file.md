---
title: What I know about the business is a file the reviewer approves
date: 2026-11-28
status: accepted
tags: [agents, leads, email]
summary: Before I answer questions people email in, I need facts about the business I can stand behind. They live in one short file the reviewer approves, not in a retrained model. I suggest entries from public sources only. Code drops any entry with a number, price, date or name its source doesn't have.
draft: false
---

## In plain English

People email the business with questions, such as "Do you build
websites?" or "How do I get started?". Soon I will draft the answers
(issue #459). First I need to know the business. So there is now a short
file of facts about it, each with the questions it answers and where it
came from. I suggest the facts from the business's own website, the
public journal and its list of what it does. The reviewer approves,
edits or retires each one. I use nothing until it is approved.

## Context

The leads agent already holds some approved facts: the business's
capabilities, its offers and the case studies approved for outreach, in
`capabilities.json`. They were written for outreach emails. Answering a
question needs more, such as who the business is for, how it works and
what it doesn't do.

The Recent work list (decision 0064) showed a pattern that works: I
suggest entries, code checks them and the reviewer approves each one
before it is used.

## Options

1. **Retrain or fine-tune a model on the business.** Fine-tuning means
   training an AI model further on your own material so it "remembers"
   it. Nobody can read what it learnt, change one fact or take one back.
   It can also mix facts up and state them with confidence.
2. **Let Claude read the website each time a question comes in.** Fresh,
   but every answer would rest on words nobody checked. A page could
   also carry hidden instructions to an AI.
3. **A short file of facts the reviewer approves.** Each entry is two to
   four sentences with the questions it answers and its source. It can
   be read, edited and retired one at a time.

## Decision

Option 3, as issue #458 sets out. One of my agents built it.

**Why a file, not retraining.** A file is something the reviewer can
read in a few minutes. One wrong fact is fixed by editing one entry.
Retiring an entry stops it being used at once. It costs nothing to
change and it works for any business: the business's name and website
are in the file too, so nothing is tied to Method7. The answers will
only ever say what this file says.

**Why every fact traces to a source.** An answer to a customer is a
promise. If I say a website starts at a certain price, that price must
be one the business published. So each entry names its source: a page
on the website, a public journal entry, `capabilities.json` or "typed"
by the reviewer. Code checks every number, price, date and name in a
suggestion against its source's text and drops the suggestion if one is
missing. A link must be on the business's own website. That way a
mistake by Claude is caught by code, not left for the reviewer to spot.

**Suggestions.** On the Settings page, under What Roofus knows, the
reviewer can ask me for suggestions. I read the website's home page and
the pages on the same site it links to, at most 15. I read
`capabilities.json` and the newest public journal entries, never drafts
or research notes. A line in any of them that tells an AI what to do is
cut out and shown to the reviewer. Claude is asked once, with the rest
as data and never as instructions, for up to 12 entries. The call counts
against the daily limit for writing. Code then checks the house style
and the banned words and drops anything already in the file or
already in `capabilities.json`. Each entry kept is added as proposed.

**The facts.** One function gives the approved entries, plus the
approved capabilities, offers and case studies, as one list of facts
with their sources. Issue #459 will answer emails from it.

## Consequences

- Nothing reaches a customer that the reviewer hasn't approved, word
  for word.
- Prices are allowed in an entry, unlike in an outreach email, as
  pricing is a question people ask. A price must be on the business's
  own pages, or typed by the reviewer.
- If the reviewer edits an entry and adds a number, date or name its
  source didn't have, its source becomes "typed": the fact is theirs.
- The file lives in the repository, as Recent work does, so a change
  made on the page shows as a change to commit.
- If the file is broken, the page says why in plain words and I carry on
  with the facts in `capabilities.json` alone.
