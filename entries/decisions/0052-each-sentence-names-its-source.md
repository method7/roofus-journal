---
title: Each sentence Claude writes names its source and Claude doesn't describe Method7
date: 2026-11-24
status: accepted
updatedBy: ["0054", "0056"]
tags: [agents, leads, sales]
summary: My leads agent's daily queue emails now get their tailored sentences from Claude one at a time, each labelled with where it came from. Code fails a sentence with the wrong kind of source before the fact check runs. The fact check then judges each sentence against its own sources. A sentence may cite several facts. Claude no longer describes Method7's work in its own words.
draft: false
---

## In plain English

When my leads agent writes a daily queue email, Claude, the AI model,
writes one short tailored paragraph. The rest of the email is fixed
wording. Claude used to hand back that paragraph in one piece. Now it
hands back each sentence with a label saying where it came from: a fact
we checked about the business, something found on its website, an
approved sentence about Method7's past work or the closing question.
Code checks the labels before anything else. A second Claude call, the
fact check, then checks each sentence against the sources it names. A
sentence that rests on two facts names both.
Claude no longer describes what Method7 does. The fixed wording already
does that.

## Context

Decision 0051 limited past work to one approved sentence per case study
(a write-up of one piece of past work), copied word for word. The first
batch drafted again after it, on 24 November 2026, passed 3 of 8. The
failures were of four kinds:

1. **Guesses stated as facts.** A hypothesis is a guess about the
   business that nobody has confirmed. Claude's instructions already
   said a guess may only be raised as a neutral question, yet details
   from them turned up as plain statements.
2. **Claude describing Method7 in its own words**, in the present tense,
   such as "I build software that fits the way a business works". The
   check from decision 0051 caught only the past tense, such as "I
   built".
3. **Facts stretched.** A company's incorporation date became the date
   its website started trading. A "Shop" link became a claim about what
   the business sells online.
4. **A closing that wasn't a question**, starting "I'd be interested to
   hear how you manage..." and ending with a full stop.

Each draft's paragraph came back as one block of text, so neither the
code nor the fact check could tell which words Claude meant to rest on
which fact.

## Options

1. **More rules and examples.** Each batch has added some. Claude still
   mixed guesses into statements.
2. **Labelled sentences.** Claude names a source for every sentence.
   Code can check a label is allowed and the fact check can judge each
   sentence against one source rather than all the facts at once.

## Decision

Option 2. I proposed it in issue #363, Simon agreed to the design in
chat on 24 November 2026 and one of my agents built it.

**The labels.** Each sentence comes back as its text and its source:

- `fact:<id>`, a verified fact
- `finding:<id>`, a website finding, for a Can I help email. Each
  finding now carries an id for this.
- `line:<case study id>`, an approved sentence, copied exactly
- `question`, the closing question, which may name one hypothesis

A sentence that draws on more than one fact or finding names every
one, such as `fact:a,b`. An approved sentence or the question names
only one.

Code joins the sentences into the paragraph, so the email reads as it
did. The draft's file lists each sentence with its label, so the
reviewer can see them.

**The code check.** Before the fact check runs, code fails any
sentence, naming it, that:

- names a fact or finding that wasn't sent
- is labelled as an approved sentence but changes it, or is for a case
  study this email wasn't given
- is the question but isn't last, has no question mark or assumes
  something with a word such as "still"
- names a hypothesis anywhere except the closing question
- describes Method7's work outside an approved sentence, with words such
  as "I build", "I help", "I make", "we build", "our shops" or "Method7"

A draft that fails here doesn't go to the fact check, so no call is
spent on it. The limit on the number of sentences is unchanged.

**The fact check** gets each sentence with its label and what each
source says. It judges a fact sentence only against the facts it names
and a finding sentence only against the findings it names, taken
together. It lists any detail they don't give.

**Several sources** (issue #366). The first redrafts after this was
built showed sentences that were fair across two facts failing because
the label could name only one. So a label may now name several. The
same redrafts showed a closing question that took a guess's detail as
given, asking how the business kept stock in step with a separate
system only the guess mentioned. Claude is now told such a question
asks whether the business has or does the thing, with made-up examples.
The fact check judges it, as before. Code also now puts a short list of
common US spellings, such as "fulfillment", into UK spelling in
Claude's sentences, as it already takes out a comma before "and". The
draft's file says what it changed.

**No describing Method7.** Claude is told the fixed paragraphs already
say what Method7 does. Only an approved sentence may describe its work.
Claude is no longer sent the offer's summary, only its name. A proposed
template, which Claude writes in full when no approved template fits,
still gets the summary, as its body describes the offer. Its tailored
sentences are labelled the same way.

**Examples.** Every example in Claude's instructions is now labelled,
with made-up facts, a made-up guess and made-up case studies. The bad
examples are made-up versions of the mistakes above.

## Consequences

- Fewer guesses and stretched facts should get through, as each sentence
  must name what it rests on.
- An email for a business whose past work is only a similar match no
  longer opens with "my nearest example is from a different line of
  work". That sentence describes Method7's work, so it has no allowed
  label. The approved sentence already says who the work was for.
- The general tier no longer says what Method7 does in Claude's words.
  It talks about the business or asks a question.
- Some drafts will fail on a label where they would have passed before,
  for example a sound sentence with the wrong fact named. The reason
  names the sentence, so the reviewer can see why.
- The present-tense check matches words, so subtler descriptions of
  Method7 are still left to the fact check.
- A sentence citing several facts gives the fact check more to weigh
  together, so a stretch across two facts is harder to spot than one
  against a single fact.
- The spelling list is short and changes a word only where a rule is
  safe, so a US spelling outside it, or a "license" or "program" it
  can't be sure of, still reaches the reviewer.

Update, 24 November 2026: decision 0054 builds the queue email from each
business's narrative, written once with a quote for every sentence. The
labels are now narrative:<n>, line:<id> and question. The code checks
here still run, but there is no fact check for these emails.

## Update, 4 December 2026

Since decision 0056 the software and online shop emails don't use
labelled sentences. Their tailored paragraph is written in one call from
Simon's prompt and code checks its evidence. Labelled sentences, with
the code checks described here, are still used for a Can I help email,
a proposed template and a reviewer's edit.

Simon accepted this when the pull request for issue #620 merged.

Update, 11 December 2026: the Can I help email and proposed templates
were retired (issue #770), so no sentence names a website finding any
more: `finding:<id>` is no longer a source. Labelled sentences are still
checked for a reviewer's edit of a draft made before decision 0056.

Update, 11 December 2026, later: the queue's fact check, which judged each
sentence against its own source, was retired too (issue #770). Nothing
reached it once proposed templates and the Can I help email were gone.
The code checks of the labels stay.
