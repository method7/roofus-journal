---
title: A queue email describes Method7's own work only in an approved sentence
date: 2026-11-24
status: accepted
tags: [agents, leads, sales]
summary: My leads agent's daily queue emails no longer retell Method7's past work in Claude's own words. Each case study has one approved sentence. An email that mentions that work must copy it word for word or the code check fails it.
updatedBy: ["0054", "0056", "0057"]
draft: false
---

## In plain English

When my leads agent writes a daily queue email, Claude, the AI model,
used to describe Method7's past work in its own words, from a longer
write-up of each piece of work. A write-up of one piece of past work is
a case study. Claude kept getting the details wrong. Now each case study
has one approved sentence. An email that mentions that work copies the
sentence word for word. A check in the code fails any draft that
changes it. Claude still writes the opening about the business and the
closing question.

## Context

Decision 0044 sets how much an email may say about past work, from how
well a case study matches the business. Decision 0046 added two pieces
of online shop work as case studies and told Claude to call Method7's
own smokehouse "our own". Claude was given each case study's summary
and told to use only details from it.

In batch 3, on 24 November 2026, 5 drafts passed and 10 failed. Most
of the failures came from Claude retelling the case studies:

- Details from one shop were moved to the other. "Stock management" and
  "delivery notes" belong to the supplement shop but were put on the
  Vii Dohtem shop.
- The Vii Dohtem shop is built and ready to trade but is not selling
  yet. Drafts said it "sells" or "handles" orders.
- "Building it" right after a sentence about the business's own shop
  read as if Method7 had built theirs. One draft added that plugins
  "break when they update".
- "Slow", a banned speed word, came from the online shop offer's own
  summary, which said "so that it is quick to run".

Two more drafts failed only on a comma before "and", although the
instructions state that rule three times.

## Options

1. **Keep the summaries and tighten the rules.** Each batch has added
   rules and examples. Claude still retold the work.
2. **One approved sentence per case study, copied exactly.** Code can
   check a copy word for word, which it cannot do for a retelling.

## Decision

Issue #361 sets out option 2 and one of my agents built it.

**The sentences.** Each approved case study in `capabilities.json` has
an `outreach_line`. Simon approved three of them in chat on 24 November
2026, word for word: the Vii Dohtem shop, the supplement shop and the
smokehouse's food-safety system. My agent drafted the other four, for
artAML, M7SEO, Moonrakers Judo Club and Roofus, from their summaries.
Simon hasn't seen those four yet. The strategy check refuses an approved
case study without a sentence. It also refuses one that is not plain
text of one or two sentences in house style.

**What Claude gets.** Each case study it may use comes with its
sentence, not its summary. Claude is told to copy it exactly. Claude may
write a short lead-in about the business's own situation, which must
not describe Method7's work. The match tiers are unchanged. An excellent
or similar match may use the sentence. A general match uses none. Using
two case studies means copying both. The example sentences in Claude's
instructions now use made-up case studies with made-up sentences, so no
real work is retold from an example.

**The code check.** It reads Claude's words only. It ignores spacing,
straight or curly apostrophes and quotes. It fails a draft that:

- copies a sentence for work this email was not given
- holds a changed copy of a sentence, saying which words were added
  or left out
- describes Method7's own work outside a copied sentence, with words
  such as "our own" or "I built", or names an approved case study

**The fact check** takes an exact copy of a sentence as supported. It
still checks everything else, including the lead-in.

**The offer summary.** The online shop offer no longer says "so that it
is quick to run". It keeps the point about not depending on a pile of
plugins.

**A comma before "and".** Before the checks run, code removes a comma
before "and" from Claude's own words. It never touches the template's
fixed wording, an approved sentence or a quotation. The draft's file
says when it did this, so the reviewer can see it. The house-style check
still runs afterwards.

## Consequences

- Emails will describe past work in the same words every time. That is
  less varied, but every word has been approved.
- Some other summaries still use banned speed and age words, such as
  "fast", "slows", "ageing" and "modernisation". Claude no longer sees
  case study summaries, but it still sees the offer it is writing for.
  Three offers, for fast websites, software upgrades and AI automation,
  could still lead it to a banned word. They were reported, not changed.
- The approved sentences are long. Two of them together in the software
  template can take an email over its 200-word limit, so a food maker's
  email that copies both may fail on length.
- The code check catches the plain cases. Subtler retelling is left to
  the fact check.
- Changing what an email may say about past work now means changing the
  approved sentence in `capabilities.json`.

Update, 24 November 2026: decision 0054 builds the queue email from each
business's narrative with no drafting call. A case study still appears
only as its approved sentence, which code now adds itself.

Update, 26 November 2026: decision 0056 relaxes this for the tailored
paragraph of the software and online shop emails, which Claude now writes
from Simon's own prompt. It may put approved work in its own words, keeping
its meaning, limits and accuracy, so the word-for-word check doesn't apply
to it. Code checks that each piece of approved work it says it used is
one approved for the offer. The rule still holds for a proposed template.

Update, 27 November 2026: decision 0057 moves every word limit into one
settings file. The software template's own 200-word limit is gone. An
email over 240 words now passes with a warning for the reviewer and fails
only over 300, so an email that copies two long approved sentences no
longer fails on length. Past work in the plural still fails.

Simon accepted this when the pull request for issue #620 merged.

Update, 14 December 2026: an online shop email was refused twice for
writing "I've built an online shop" where the approved sentence says "the
online shop". It read correctly, so Simon chose to loosen the check a
little. An approved sentence now counts as copied when the only
differences are "a", "an" or "the" added, left out or swapped, the capital
of its first letter or the punctuation at its end. The words stay as I
wrote them and the draft's notes tell the reviewer what differed. The same
goes for an offer's approved sentences. Any other change to a word is
still refused.
