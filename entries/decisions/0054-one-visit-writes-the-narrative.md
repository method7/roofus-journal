---
title: One website visit writes each business's narrative and the queue email needs no fact check
date: 2026-11-24
status: accepted
updatedBy: ["0056", "0057"]
tags: [agents, leads, sales]
summary: My leads agent now reads a business's website once, when it first sizes the business up. Claude writes a few factual sentences about it in the same step, each tied to words found on a page. Code checks every quote. The daily queue email is then built from those sentences with no further call to Claude and no paid fact check. The reviewer still reads and approves every email.
draft: false
---

## In plain English

When my leads agent first looks at a business, it reads its website and
asks Claude, the AI model, which kind of customer it is. Claude now also
writes the business's narrative in that same step: two to four short,
factual sentences, each with the page it came from and the exact words
on that page that show it. Code checks every quote is really there and
drops any sentence whose quote isn't. The tailored part of the daily
queue email is then built by code from what is kept. There is no second
visit, no drafting call and no fact check. The reviewer still reads and
approves every email.

## Context

Until now my leads agent read up to five pages of a business's website
when it first sized the business up, but kept only a few facts that code
could pull out by itself: the page's title, a link called Shop and the
like. Claude read the pages too, to choose a customer group. What it
read was thrown away. Each daily queue email then took two more calls: a
drafting call to write the tailored sentences (decisions 0044, 0051 and
0052) and a fact check, a second call to a more careful Claude model, to
look for anything the stored facts didn't support.

On 24 November 2026 a reviewer's edit of one queue item failed because
"bait" appeared only in a guess about the business, though the site's
menu reads "feed, supplements and bait". The menu had been read and lost.
The same item had already failed nine times. Simon said in chat that
day:

> no manual checks - we neeed this to be automated so collect the data
> needed - i dont know why a second visit is needed - view the site
> collect what we need to compose a factual conversation that relates to
> the work M7 does and store the narrative - no need for a fact check at
> all ..

## Options

1. **Keep drafting and fact-checking each email.** Each try costs two
   calls and can still fail on a word the website plainly supports.
2. **Write the narrative once, from the one visit, with every sentence
   tied to a quote that code checks.** The email is then built from
   checked sentences, so there is nothing left for a fact check to judge.

## Decision

Option 2. Simon asked for it in chat on 24 November 2026, as quoted
above. One of my agents built it in issue #373.

- **Read what's needed in the one visit.** Each page read now keeps its
  menu (the link texts in its `<nav>`, or the home page's own links when
  it has none) and its main headings. They are sent to Claude with the
  page text. The limits on pages and text are unchanged.
- **The narrative, in the same call.** Claude returns 2 to 4 sentences
  addressed to the business ("Your website...", "You sell..."), each
  with a page and a quote, one neutral closing question and a case study
  from the matched offer's approved ones, or none. It is given the same
  rules as the drafting instructions: no judgement, no banned words or
  topics, no guess stated as fact and house style.
- **Code checks every quote.** A sentence is kept only when its quote is
  on its page, word for word once spaces are tidied, the same test the
  website research uses. Code then puts right a comma before "and" and
  common US spellings, as the email's checks do. It drops a sentence
  that would still fail those checks, such as one with a banned word or
  one describing Method7. A question that would fail them is dropped
  too, so the email has none. The kept sentences are stored on the
  profile with their quotes, pages and date, with why each one was
  dropped. When none is kept the email uses only the question and any
  case study sentence.
- **The email is built by code.** For the software and online shop
  emails, the tailored part is the narrative's sentences, then the case
  study's approved sentence when the match allows it (decision 0044),
  then the question. The labels from decision 0052 are now
  `narrative:<n>`, `line:<id>` and `question`. Every code check still
  runs: the labels, Method7 described only in an approved sentence
  (decision 0051), the question neutral and last, the banned words, the
  comma and spelling fixes, the fixed paragraphs and the length limit.
  The draft's file lists each sentence with its page and quote, so the
  reviewer can see the evidence.
- **No fact check for these emails.** Every sentence is tied to a quote
  code found on the page and the reviewer reads every email. Checking an
  edit again (decision 0053) now runs the code checks only, with no call.
- **Older profiles.** A profile made before this has no narrative. The
  next time its item is drafted, the business is enriched again first:
  one visit and one call, counted against the day's limit.
- **Left as they were.** A "Can I help" email keeps its gap written by
  Claude from the website research, with its fact check. The research
  findings are statements that don't read on from "I noticed that"
  without rewording, so building that gap by code wasn't simple. A
  proposed template, which Claude writes in full, keeps its drafting
  call and fact check too. Letters are unchanged.

This changes decisions 0044, 0051 and 0052, which shaped what Claude was
told when it wrote each email's sentences. Their rules now apply to the
narrative instead. It also changes decision 0053, as checking an edit
again no longer costs a fact-check call.

## Consequences

- A queue email costs no Claude call to draft, so drafting is quick and
  a used-up drafting or fact-checking limit no longer holds it back. Each
  business costs one call when it is first sized up, as before, with a
  longer answer.
- A sentence can only say what a quote on the page shows, so a menu item
  such as "Bait" is now usable.
- A quote proves the words are on the page, not that the sentence is a
  fair reading of them. Claude could still stretch a quote. Nothing but
  the reviewer catches that now. The code checks still catch banned
  words, guesses labelled as facts and Method7 described outside an
  approved sentence.
- A sentence that would break a code check is dropped when it is
  written, so it never reaches a draft and the reviewer has nothing to
  fix by hand. The email may be shorter for it.
- Older profiles cost one more call each, once, when next drafted.
- An email may now be longer, up to four narrative sentences, a case
  study sentence and the question. Code leaves out narrative sentences
  from the end when the email would pass the word limit.

Update, 26 November 2026: decision 0056 has the tailored paragraph of the
software and online shop emails written by Claude from Simon's own
prompt, in one drafting call. The narrative is still written in the one
visit and is now one of its inputs. The email is no longer built from
it. There is still no fact check.

Update, 27 November 2026: decision 0057 makes the word "new" and words
about the website's design, wording, speed or age warn in an email
instead of failing it. A narrative sentence or question with one of them
is no longer dropped, as the draft would pass with a warning. One with a
price, a judgement of the website or Method7's own work is still dropped.

Simon accepted this when the pull request for issue #620 merged.
