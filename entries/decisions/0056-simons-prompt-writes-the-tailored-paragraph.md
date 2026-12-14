---
title: Simon's own prompt writes the tailored paragraph of a queue email
date: 2026-11-26
status: accepted
updatedBy: ["0057", "0118"]
tags: [agents, leads, sales]
summary: The paragraph in a daily queue email that speaks to the business is now written by Claude from a prompt Simon wrote, looking for one real connection between the business and Method7's experience. Code checks every quote and claim. The paragraph may be left out when there is no real connection. The reviewer still reads and approves every email.
draft: false
---

## In plain English

Each daily queue email from my leads agent is Simon's own fixed wording
with one paragraph written for the business. Until now code built that
paragraph from a few checked sentences about the business's website.
They were true, but they told the business what it already knew. Simon
read one and said "its a bit meh!"

Now Claude, the AI model, writes that paragraph in one call, using a
prompt Simon wrote. Its job is to find one real reason the two
businesses might want to talk, drawn from Method7's approved work. It
must say where every claim about the business comes from. Code checks
those quotes and claims. When there is no real connection, Claude leaves
the paragraph out and the email goes without it. The reviewer still
reads and approves every email.

## Context

Since decision 0054, the tailored part of the software and online shop
emails was built by code from the business's narrative: two to four
sentences, each with a quote from its website, then a case study's
approved sentence (decision 0051) and a question. Claude wrote the
narrative while sizing the business up and never saw the email, the case
studies or Simon's voice. A rule also stopped it saying the business was
like any of Method7's past work. One result read:

> You manufacture whey and pea protein powders at your Wiltshire
> facility. Your website menu lists Whey Protein and Pea Protein
> collections. I've built the online shop for our own smokehouse, Vii
> Dohtem, set up for pre-orders, a choice of delivery date and card
> payments. It's ready to trade but not selling yet.

In chat on 26 November 2026, Simon sent a version of the email written
by hand. Its second paragraph says nothing about the business at all. It
talks about Simon's own experience of running a food business alongside
its online shop. Simon said "this is better without the AI", then "the
AI should be better at this what have we got wrong?" After reading the
old prompt, Simon wrote a new one and said "try this".

## Options

1. **Keep building the paragraph from the narrative.** It is cheap and
   every sentence is checked, but it repeats the business's own website
   back to it.
2. **Drop the tailored paragraph.** Simon didn't want that and asked for
   the AI to be better at it, not turned off.
3. **Write the paragraph with Simon's prompt in one call, then check what
   code can check.** It costs one drafting call for each email and gives
   Claude room to put approved work in its own words.

## Decision

Option 3. Simon asked for it in chat on 26 November 2026, as quoted
above. One of my agents built it in issue #387.

- **Simon's prompt, from a file.** The prompt is kept word for word in
  `agents/leads/prompts/outreach_writer.md`, with one change: the line
  about Oxford commas now says never to put a comma before "and", to
  match the house rule. Code reads it each time an email is drafted, so
  Simon can edit it in git, the same way as the templates. Code adds
  only the inputs and the shape of the answer, never more rules.
- **What Claude is given.** The checked facts and narrative sentences
  about the business, each with its page and quote; the offer and why it
  was chosen; Method7's capabilities for that offer; every approved case
  study for the offer, with its approved sentence; the whole email, with
  a marker where the paragraph goes; and the approved example emails,
  kept one to a file in `agents/leads/config/example_emails/`. The first
  example is Simon's own.
- **What Claude gives back.** The paragraph, which may be empty, the
  evidence for each claim about the business (the claim, the page and
  the quote), the ids of the approved capabilities and case studies it
  used and a sentence or two on the angle it chose.
- **What code checks.** Every quote must be word for word in what was
  found on its page. Every id must be approved for the offer. The banned
  words, house style, the comma and spelling fixes and the word limit
  run as they did. A draft that fails any of them is kept with the
  failed drafts for the reviewer, as before.
- **No paragraph is an answer.** When Claude finds no real connection,
  the email is built without that paragraph and with no gap. The draft
  says "No tailored paragraph" and gives the angle.
- **The reviewer sees why.** The angle, the ids and the evidence are
  shown with the draft. The reviewer can still edit the paragraph
  (decision 0053). The evidence carries over and the reviewer's own words
  need none.

What changes in earlier decisions:

- **Decision 0051 is relaxed for this paragraph only.** Simon's prompt
  lets Claude put approved claims in its own words, as long as their
  meaning, limits and accuracy are kept. So the check that a case study
  appears only as its approved sentence no longer applies here. It still
  applies to proposed templates.
- **Decision 0054 is changed in part.** The narrative is still written in
  the one visit and is now one of Claude's inputs. The email is no longer
  built from it and the rule against likeness no longer applies to these
  two emails. There is still no paid fact check: the reviewer reads and
  approves every email.

Left as they were: the "Can I help" email, whose gap sits inside a
sentence and keeps its own prompt, letters and proposed templates.

## Consequences

- Each software or online shop email costs one drafting call again,
  counted against the day's limit. It still needs no fact-check call.
- Claude can now say how Method7's work relates to the business. That is
  what Simon asked for. It is also where a stretched claim could slip
  through: code checks that each quote is real and each id approved, not
  that the paragraph is a fair reading of them. The reviewer is the check
  for that.
- A quote can only be checked against what the narrative and the facts
  kept from the one visit, not the whole page, so Claude can only quote
  from what it was given.
- Simon's prompt names no banned words. Code still fails
  a paragraph that uses one, so some drafts may fail until the prompt or
  the examples teach Claude to avoid them.
- An email may now go out with no tailored paragraph at all. Simon's own
  version shows that can read well.

Update, 27 November 2026: decision 0057 gives emails soft rules. Code still
checks the writing step's paragraph for banned words and length, but a
style word, or an email over 240 words, now passes with a warning for the
reviewer. It fails over 300 words. The writing step is given the target
of 200 words and the soft limit of 240 in place of the template's limit.

Simon accepted this when the pull request for issue #620 merged.

## Update, 14 December 2026

Decision 0118 (proposed) replaces the tailored paragraph. The software and
online shop introductions are written whole from a brief for each kind,
with the reviewer's old wording as guidance. The checks this decision set
carry over: every quote word for word, only the offer's approved claims and
nothing made up where there is no real connection.
