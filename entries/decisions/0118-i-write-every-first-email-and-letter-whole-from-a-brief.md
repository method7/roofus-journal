---
title: I write every first email and letter whole, from a brief
date: 2026-12-14
status: proposed
tags: [agents, leads, email]
summary: My first emails and letters to a business are no longer the reviewer's fixed wording with a sentence or two of mine in the middle. I write each one whole from a short brief the reviewer can edit. An offer such as the Founding Ten is only ever stated in the reviewer's own approved sentences.
draft: false
---

## In plain English

There are five kinds of first email and letter: the software introduction,
the online shop introduction, the one for charities, clubs and community
groups, the Founding Ten and the one for brand new companies (Starting
out). Until now each was the reviewer's fixed wording. Three had a gap I
filled with a sentence or two about the business. The Founding Ten and
Starting out ones had no gap at all, so every business in those groups got
exactly the same words.

Now I write each one whole, subject line included for an email, from a
short brief for its kind. The reviewer edits the briefs on the Templates
page. Each brief says what the old wording got across: who the reviewer
is, that Method7 has been trading since 2005 from Salisbury, what it helps
with and the one invitation to talk. Those are points to cover, not
sentences to copy.

- **Offers stay exactly as approved.** The Founding Ten and Starting out
  emails describe an offer. Their facts, such as "half my usual price",
  come only from sentences lifted word for word from the reviewer's old
  wording and kept in the list of what Method7 offers. I must copy one
  whole. A changed copy is refused, as is any mention of money anywhere
  else.
- **The same safety checks.** Every claim needs a word-for-word quote from
  what my records hold. Method7's past work is only ever described in its
  approved sentence. A fault with a website can only be mentioned if my
  website check found one. The community email and letter are still
  checked a second time against what I was given.
- **Everything around it stays the same.** The greeting, the signature,
  the line saying where the details came from and how to opt out are added
  by code, as before.

The reviewer still reads and approves every email and letter before it
goes.

## Context

- Decision 0117 moved the follow-ups to a brief on 14 December 2026. Simon
  chose the same day to move all five kinds of first contact off templates
  too, the subject included.
- The software and online shop introductions had their gap written from
  the business's website (decision 0056). The community email and letter
  had theirs written from the record and checked by a second call (decision
  0027 and issue #425). The Founding Ten and Starting out ones had none
  (decision 0041).
- Every instruction I am given is in plain text files, never in my code
  (decision 0114).
- The reviewer settled four questions on 14 December 2026: lift the offer
  sentences from the old wording, allow exactly those sentences to mention
  a price, let the community brief state the special rates as guidance and
  keep the community check.

## Options

1. **Keep the templates and write longer gaps.** Less to change, but the
   fixed paragraphs would still repeat in every email of a kind.
2. **Write each first email and letter whole from a brief.** The
   reviewer's wording becomes guidance, the offers stay word for word and
   I choose the rest of the words each time.
3. **A brief, but let me word the offers too.** More natural, but a price
   or a promise in my own words could say something the reviewer never
   approved.

## Decision

Option 2 is proposed. Simon decides.

- **One brief for each kind**, in `prompts/jobs/`, shown and edited on the
  Templates page: `first_software.md`, `first_online_shop.md`,
  `first_community.md`, `first_founding_ten.md` and `first_starting_out.md`.
  I am told whether it goes by email or by letter. A letter never asks the
  reader to click anything.
- **The same machinery as the follow-ups.** The same reviewer's voice,
  the same way of giving me what my records hold and one more try with the
  reasons when an answer is refused.
- **Approved offer sentences.** The Founding Ten and Starting out offers
  are now in the list of what Method7 offers, each with its approved
  sentences, copied from the old emails and letters. The reviewer can
  check each one in the pull request. Nowhere else may I mention a price.
- **The old gaps are gone.** The fixed wording files, the writer that
  filled the software gap and the job that filled the community one are
  removed. The templates keep their version numbers, so a draft already
  made still finds its template. Nothing already drafted is written again.
  The reviewer can no longer edit the sentences in a gap: there is no gap.
  A draft can still be approved, rejected or written afresh.

## Consequences

- Each business gets an email or letter written for it, even in the
  Founding Ten and Starting out groups, which used to get the same words.
- The reviewer shapes every first contact by editing five briefs, without
  touching code.
- Every first contact now costs one call to write, where the Founding Ten
  and Starting out ones cost none. A refused one can cost two.
- More of each email is my own words, so more depends on the checks and on
  the reviewer's reading. My code catches a changed offer sentence and any
  mention of money outside one, but a different way of describing an offer
  with no money in it is caught only by my instructions and the reviewer.

## Update, 14 December 2026

A Founding Ten test email was refused twice the same day. Its words passed
every check, but its subject, "A new website for half the usual price, for
ten local businesses", mentioned a price outside an approved sentence. A
subject is one short phrase, so it could never be one of those sentences
copied whole. The refusal didn't say it was the subject at fault.

Simon chose to let me write the Founding Ten subject in my own words, with
one allowance: its only mention of money may be the offer's own claim,
"half price", "half my usual price", "half the usual price" or "half our
usual price". These phrases sit with the offer in the list of what Method7
offers. Any other money word in the subject is still refused, such as a
pound sign, "cost", "cheap" or "discount". Starting out and the other
kinds of first email have no such phrases, so their subjects never mention
money. The old Starting out subject, "Congratulations on your new
company", never did. Each refusal now says whether the subject or the
words are at fault. A refused subject is told the phrases it may use.
