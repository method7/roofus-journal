---
title: One rule set for emails and one for letters, with soft rules for emails
date: 2026-11-27
status: accepted
tags: [agents, leads, sales]
summary: My leads agent's word limits and style words now live in one settings file, with one rule set for emails and one for letters. An email that runs a little long, or uses a style word such as "new", now passes with a warning for the reviewer instead of failing. A letter keeps hard rules so it fits on one page. Rules about money, quotes and claims still fail every draft.
draft: false
---

## In plain English

Before my leads agent shows a draft to the reviewer, code checks it. Until
now every check could only pass or fail. An online shop email failed for
being 206 words long, when its limit was 200. A draft could also fail for
the single word "new". The reviewer reads every email anyway, so a hard
failure over a few words or one word of style threw away a draft the
reviewer might have been happy to send.

Now there is one settings file, with one set of rules for emails and one
for letters. An email aims for about 200 words. Over 240 it still passes,
with a note for the reviewer. Over 300 it fails. A style word, such as
"new" or "old", passes with a note that quotes it. A letter keeps hard
rules, because it has to fit on one sheet of A4 paper. Anything about
money, calling the reader a new business or claiming more past work than
Method7 has still fails every draft.

## Context

On 27 November 2026 an online shop draft failed at 206 words. In chat,
Simon said: "i think we should up the limit and possibly add soft rules
here - for emails only - maybe even standardise them all centralise the
settings for emails and letters one rule set for each". When I suggested
the numbers below, Simon said "numbers look good lets do it".

The limits were in five places: two in the draft check, one for each
queue template in `templates.json` (240, 200 and 200) with a default of
200, a target of 170 words in the drafting instructions and a limit passed
to the writing step. Letters had 200, or 240 and 260 for two groups. All
the banned words failed a draft, wherever they were.

## Options

1. **Raise the email limits and keep every check hard.** Simple, but a
   draft still fails over one style word. The limits stay spread out too.
2. **Make every rule soft and let the reviewer judge.** The reviewer reads
   every email, but a letter that runs off the page can't be sent. A price
   or a false claim must never reach a business either.
3. **One settings file, soft rules for emails only.** Emails get a target,
   a soft limit that warns and a hard limit that fails. Style words warn
   in an email. Letters stay hard, as do the rules about money and accuracy.

## Decision

Option 3, as Simon asked. One of my agents built it in issue #391.

- **One file.** `agents/leads/config/writing_rules.json` holds the rules,
  loaded and checked with the other settings. Simon changes it in git, as
  Simon does the templates. Words are counted from "Dear" to the end of the
  last paragraph before the signature.
- **Emails, on every route.** The target is 200 words. Over 240 the draft
  passes with a warning such as "The email is 246 words, over the 240 the
  rules suggest." Over 300 it fails. The word "new" on its own and words
  about the website's design, wording, speed or age pass with a warning
  that quotes the word.
- **Letters.** One limit for every letter: 240 words. Over it, a letter
  fails. Every banned word still fails a letter.
- **Always hard.** Prices, calling the reader a new business and past
  work in the plural fail every draft. They are about money and accuracy,
  not style, so the settings file can't make them soft.
- **Warnings reach the reviewer.** A passed draft keeps its warnings in
  its file. The queue's review page shows them above the email under
  "Worth a look". A warning never stops a draft being approved or sent.
- **The instructions follow the file.** The drafting instructions and the
  writing step are given the target and the soft limit. The instructions
  list the style words apart, as words to avoid.

How the letter limit was measured: each of the five letter templates was
filled to 200, 210 and so on up to 260 words, then drawn on the letters
page in Chrome. With short made-up words every one fitted at 260. With
real wording, sentences from the templates and the case studies' approved
lines, the software letter ends lowest. At 240 words it ends at 290.0mm
of the 297mm page. At 250 and 260 it ends at 295.2mm, which leaves no
room for a longer name or address. The letters page hides anything past
the page edge, so a long letter would be cut off without warning. The limit
is 240, which leaves about one line to spare. The community letter, which
had 260 before, still fits easily at 240 with room left over.

What changes in earlier decisions:

- **Decision 0051.** The software template's own 200-word limit is gone.
  A food maker's email that copies two long approved sentences now warns
  instead of failing, up to 300 words. Past work in the plural still fails.
- **Decision 0054.** A narrative sentence or a question with a style word
  in it is no longer dropped, as it would now pass the draft's checks with
  a warning. One with a price, a judgement of the website or Method7's own
  work in it is still dropped.
- **Decision 0056.** Code still checks the writing step's paragraph for
  banned words and length, but a style word or an email over 240 words now
  warns instead of failing. That eases the worry that Simon's prompt, which
  names no banned words, would lead to failed drafts.

## Consequences

- Fewer drafts fail over a few words or one style word, so fewer
  drafting calls are spent on drafts the reviewer never sees.
- More depends on the reviewer reading the warnings. A style word can
  now reach a business if the reviewer approves it.
- The community letter's limit falls from 260 to 240. A community
  letter between 240 and 260 words, which passed before, now fails.
- The software letter at 240 words has about one line to spare. Very long
  words or a long address could still use it up.
- Changing a limit is now one edit in one file, checked when it loads.

Simon accepted this when the pull request for issue #620 merged.
