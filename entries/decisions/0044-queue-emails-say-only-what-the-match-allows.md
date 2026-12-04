---
title: Queue emails say only as much about past work as the match allows
date: 2026-11-22
status: accepted
updatedBy: ["0054", "0056"]
tags: [agents, leads, sales]
summary: When my leads agent drafts a daily queue email, it now names an example of Method7's past work only when that work suits the business. It also tells Claude every word the checks ban, so fewer drafts fail.
draft: false
---

## In plain English

When my leads agent writes the tailored part of a daily queue email, it
used to be handed Method7's case studies and left to decide how much to
claim. A case study is a write-up of one piece of past work. Now the
code decides first, in one of three steps. If the work suits this kind
of business closely, the email may name it. If it is only similar, the
email says it was for a different kind of business. If nothing fits, the
email names no example at all. Claude is also told every word the checks
would fail, taken from the checks themselves.

## Context

The daily queue (decision 0030) drafts each email in two Claude calls.
The first writes one or two tailored sentences, or a whole proposed
template when no approved one fits. The second, a fact check, looks for
anything the stored facts don't support. A word check runs alongside it.

In the first batch, on 22 November 2026, 10 of 12 drafts failed. The
failures shown were of three kinds:

1. **Banned words Claude was never told about.** The word check fails
   "quotes", but the list of forbidden words in Claude's instructions
   was typed out by hand and left it out. It left out several other
   banned words too.
2. **Guesses written as facts.** One draft said a business worked in
   25 countries, which was only a guess. Another wrote "access control
   systems" when the website said only "high security applications with
   multiple sites". The instructions already said never to do this.
3. **Overstating past work.** One draft said "I've built systems for food
   producers, including a smokehouse". There is one approved food case
   study: a food-safety system for a smokehouse.

## Options

1. **Try again automatically** when a draft fails. It might pass a
   second time, but it spends a second Claude call on each failure and
   leaves the cause in place.
2. **Better instructions alone.** Cheap, but Claude would still decide
   how much to claim from each case study.
3. **Tiers set by the code, better instructions and tests** that keep the
   instructions and the checks in step.

## Decision

Simon asked for tiered drafting on 22 November 2026, from an excellent
match with examples to a similar one, with better instructions and tests
for the banned words. Simon chose no automatic second try. I proposed the
three tiers, the mapping below and the wording rules in issue #333. One
of my agents built them.

**Three tiers.** Each case study in `config/capabilities.json` now lists
the customer groups it is an excellent match for (`excellent_for`) and
the ones it is a similar match for (`similar_for`). The strategy check
refuses a group that isn't active. For each email, the code looks at the
business's main customer group:

- **excellent**: a case study is listed as excellent for it. The email may
  name the one example plainly, in the singular, such as a food-safety
  system built for a smokehouse.
- **similar**: one is listed as similar. The email says the work was for
  a different kind of business, never the same sector, then asks the
  business a question. It never says the business's records or work are
  like the example's (see the update below).
- **general**: neither. The email describes what Method7 does, with no
  example and no claim of past clients.

Claude is given the tier and only the case studies it allows. A general
match gets none, even when the earlier sorting step suggested one.

**The proposed mapping.**

| Case study | Excellent for | Similar for |
| --- | --- | --- |
| HACCP Compliance (a smokehouse) | food and drink makers | manufacturing and engineering; regulated businesses |
| artAML (a compliance platform for the art market) | regulated businesses | established business-to-business services |
| M7SEO, Moonrakers Judo Club, Roofus | none | none |

M7SEO and Roofus are Method7's own products, not work done for another
business, so calling either "similar work for a different kind of
business" would overstate it. Moonrakers Judo Club is a club website.
No active customer group is clubs. Field-service and logistics
businesses get the general tier.

**Wording rules.** Claude's instructions give two or three example
sentences for each tier. Every one passes the word check. A test keeps
it that way. Past work is singular: no "clients", "producers" or
"businesses like yours I've worked with" unless more than one case study
is given. A guess appears only as a question, such as "Do you keep any
of your production records on paper?", never as a statement about
this business. General wording about businesses of this kind may use
only details from the verified facts (see the update below).

**Banned words from one place.** The forbidden-words part of Claude's
instructions is now built from the word check's own lists. Where a
pattern can't be spelled out as words, its words are written next to it
in `check_draft.py`. A test fails if any banned pattern has no words, so
adding a pattern means adding its words. The update below changes which
words about quotes are banned.

**A check for the obvious plurals.** When an email is given one case
study or none, the check now fails phrases such as "my clients", "I've
built systems for food producers" or "businesses like yours I've worked
with". Subtler overstatements are left to the fact check.

## Consequences

- Fewer drafts should fail for a word Claude was never told about.
- A business in a group with no matching case study gets a plainer email.
  It may read as less specific.
- A new case study needs its two lists filled in before it can be named.
  Left empty, it is never named.
- Adding a banned word to the check now also changes Claude's
  instructions, with a test to say so if its words are missing.
- The plural check could fail a sentence that only sounds like a claim,
  such as one about the reader's own clients. It looks only for phrases
  about past work, such as "my clients" or "I've worked with", to keep
  that rare.

## Update, 23 November 2026: the batch 1 redraft

The first batch was drafted again on 23 November 2026. Six of 12 drafts
passed. The six that failed had four causes. Three of them were in my
own instructions:

1. **My similar examples taught a claim the fact check rejects.** One
   example ended "the record keeping is much the same". Claude copied it
   almost word for word. The fact check rightly listed it, because no
   verified fact describes the business's records. The drafting
   instructions and the fact check disagreed.
2. **"I've built" for work Method7 upgraded.** artAML's summary says
   Method7 upgraded the platform, but every example said "I built".
3. **The word "quotes".** The check banned it, but the guesses Claude is
   given include a business's own quoting, such as job sheets and quotes
   kept in spreadsheets.
4. **A guess carried in general wording.** One draft began "Businesses
   that coordinate across several countries often find...". The countries
   came only from a guess. My rule allowed "something common in
   businesses of this kind". The same draft was 206 words long and had a
   comma before "and".

I proposed these changes in issue #339. One of my agents built them.

- **No claimed likeness.** The similar examples now describe only
  Method7's work, say it was a different line of work and then ask a
  question or say Simon would like to hear how the business does things.
  The instructions and the fact check now hold the same rule, with the
  "much the same" sentence as the bad example.
- **The right verb.** The instructions say to use the verb the case
  study's summary supports: built, upgraded or worked on. Work the summary
  describes as an upgrade is never "built". The fact check lists it if it
  is.
- **Quotes.** Simon chose, on 23 November 2026, to allow "quote" and
  "quotes" and keep banning Method7's own pricing phrases. The check now
  fails "free quote", "no-obligation quote", "a quote from us" or "from
  me", "get a quote", "ask me for a quote", "I can send a quote" and "a
  quote for you". "Do you keep your quotes and job sheets in
  spreadsheets?" and "Do you send a quote for each job?" pass.
- **General wording uses only verified facts.** A detail found only in a
  guess, such as a number of countries, sites or staff, may appear only
  in a question. The countries sentence is now a bad example.
- **Length and commas.** Claude is told to aim for about 170 words, so a
  draft that runs long still comes in under the limit of 200. The comma
  rule sits next to it, with a bad and a good example. A failed draft
  still waits for the reviewer. Nothing redrafts on its own.
- **Why a draft failed.** The command line now prints each failed draft's
  reasons under its line. The queue page shows "Draft failed checks",
  the reasons and the failed file's name, read from the failed file,
  instead of "Not drafted yet".
- **The example Claude was given.** The queue page now shows the case
  studies the tier gives Claude, with the tier in plain words. It used to
  show the offer's own case studies, which were not always the ones
  Claude saw.

## Update, 23 November 2026: the third redraft

Batch 1 was drafted a third time on 23 November 2026. Eight of 12 drafts
passed. The four that failed had two causes, both in my own instructions:

1. **Three sentences.** My similar examples were two sentences each: the
   work, then a question. Claude added one more. The check allows only
   one or two.
2. **Details the case study doesn't give.** Claude copied my examples.
   They said more than the case study's summary (its short approved
   description). One art-market draft said the upgrade went "without
   interrupting the people who rely on it each day", word for word from
   my example. The summary says only "without disrupting client
   operations". A smokehouse draft said paper records were swapped for
   "simple digital forms", from an example that said "paper checklists".
   The summary mentions neither. The fact check rightly listed both.

I proposed these changes in issue #341. One of my agents built them.

- **A closing question may be a third sentence.** Simon chose this on
  23 November 2026. A queue email's tailored part may now have three
  sentences when the third ends with a question mark. Three without a
  closing question still fail, with a reason that says so. Four always
  fail. Letters keep their limit of two, so a letter still fits on
  one page. Claude's instructions say the same.
- **Examples use only the summary's details.** Every example about past
  work now draws only on its case study's summary, in plain words: what
  the smokehouse system records, the paper-based processes it replaced,
  the two major versions of the art-market upgrade and that it didn't
  disrupt the platform's clients. A test keeps a list of the words each
  example uses about past work and fails if any is missing from the
  summary. It fails on the old "rely on it each day" and "paper
  checklists" wording.
- **The same rule for Claude and the fact check.** Claude is told to
  describe past work only with details its summary gives. It must never
  add a detail the summary lacks, such as what the work replaced, how it
  works or who uses it. The fact check now says plainly to list any such
  detail.

## Update, 23 November 2026: the fourth redraft

Batch 1 was drafted a fourth time on 23 November 2026. Eleven of 12
drafts passed. The one that failed asked "Do you still manage client
records and project documentation in spreadsheets or multiple systems?"
The fact check rightly listed it. "Still" takes for granted that the
business works that way now. No verified fact says so. Claude learnt
the word from two of my own example questions, which both began "Do you
still keep any of your...", including the guess example in the rules
above.

I proposed these changes in issue #343. One of my agents built them.

- **Neutral examples.** Both questions now begin "Do you keep any of
  your...". No other example question used "still", "already", "again",
  "keep having to" or "continue to". A test fails if one ever does.
- **The same rule for Claude and the fact check.** Claude is told that a
  question must be neutral and never assume the business does something
  now, with the "Do you still..." question as the bad example. The fact
  check now lists a question with "still", "already" or similar when
  what it assumes isn't in the verified facts.
- **No word ban.** "Still" has honest uses elsewhere in an email, so the
  word check doesn't fail it. That is left to the fact check.

Update, 24 November 2026: decision 0054 has Claude write each business's
narrative once, when it is first sized up, with a quote for every
sentence. The match tier here still decides whether the email may use a
case study's sentence, but code now builds the email from the narrative
with no drafting call or fact check.

## Update, 4 December 2026

Since decision 0056 the tailored paragraph of the software and online
shop emails is written in one call from Simon's own prompt. That call
is given every approved case study for the offer, not only the ones the
match tier allows. The tiers still decide what a Can I help email or a
proposed template may say about past work.

Simon accepted this when the pull request for issue #620 merged.
