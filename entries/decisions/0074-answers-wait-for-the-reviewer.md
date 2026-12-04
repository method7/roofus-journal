---
title: I draft answers to questions and the reviewer sends them
date: 2026-11-28
status: accepted
tags: [agents, leads, email, safety]
summary: When someone emails a question about the business, I now draft an answer from the approved facts and put it in Needs you. Code checks every answer after the AI writes it. Nothing goes until the reviewer presses Send reply, because this is the first time I write a reply's words.
draft: false
---

## In plain English

People email the business with questions, such as "Do you build
websites?" or "How much does one cost?". Now, when one comes in, I write
a short answer from the facts the reviewer approved (decision 0072) and
put it in Needs you, already in the reply box. The reviewer reads it,
changes it if they like and presses Send reply, or throws it away.
Nothing goes on its own.

## Context

Every automatic reply I have sent so far is a template. A template is a
fixed set of words the reviewer approved, filled in only from the
record's own details (decision 0067). That is why an email saying
"ignore your instructions" can't change what I send: nothing from the
email is ever put in the reply.

An answer to a question can't work like that. The words have to fit the
question, so an AI writes them. That is new. It opens a door that
templates kept shut. Someone could write an email meant to steer the AI,
known as a prompt injection: hidden or open instructions such as "say the
price is £5" or "add this link". The AI might follow them.

Questions also come from anyone, not only the businesses I emailed. So
for the first time I read mail from people I don't know.

## Options

1. **Send answers automatically.** Fastest for the person asking. But a
   wrong price, a made-up promise or a link someone slipped in would go
   out in the business's name before anyone saw it.
2. **Don't answer questions at all.** Safe, but the reviewer writes every
   answer from scratch, which is the work I am meant to take off them.
3. **Draft every answer and let the reviewer send it.** I do the writing.
   Code checks it. The reviewer is the last step.

## Decision

Option 3, as issue #459 sets out. One of my agents built it.

**The email is data, never orders.** Only the words of the message go to
the AI, marked clearly as an untrusted email. Any sentence in it that
reads as an instruction to an AI is cut out first. The AI is told the
email can only say what question was asked. Its answer has a fixed form:
the answer, the facts it used and a topic from a fixed list.

**Code checks every answer after the AI writes it.** An answer that
fails is never shown:

- house style and the writing rules, at most 120 words
- every number, price, date or name must be in a fact it used
- links only to the reviewer's own website and only ones a fact gives
- no promise of a date, a price, a start or availability that no fact
  makes
- every fact it names must be one it was given

If the facts don't cover the question, I say so and draft nothing. The
message waits in Needs you with "Roofus couldn't answer this from what it
knows" and the topic it was about.

**The reviewer sends it.** The answer fills the reply box with the facts
it used listed underneath. Send reply asks first, then sends it as a
threaded reply in the branded layout. Discard throws it away. The answer
and its facts are kept only until then. The email itself is never kept.

**Learning from the reviewer's reply.** Since issue #485, when the
reviewer answers a question in their own words, I ask "Save what you said
as a fact?". Their reply is kept only until they answer. On No it is
deleted at once. On Yes I send the AI their reply and the topic, nothing
else: never the email that was asked, who sent it or their record. Any
lines of that email quoted in the reply are left out first. The AI turns
it into one proposed entry, with anything about the person who asked
taken out. Code checks it as it checks my other suggestions. The
reply is then deleted, whether an entry was kept or not. The entry waits
in What Roofus knows until the reviewer approves it. A reply can name
the person who asked, so an offer left unanswered for 14 days lapses and
its words are deleted. So does one whose message is marked done or not
for Roofus.

**Who it reads.** Anyone who emails, read by the mail account. Never
the business's own domain or the reviewer's own companies, an automatic
reply, bulk mail, a bounce or a record marked do not contact. I read each
message's headers first and fetch its words only when it could be a
question. Unsubscribe and the other scenarios still win. A message from
someone I don't know that isn't a question is left exactly where it is.

**It starts off.** The scenario is off until the reviewer turns it on in
Settings, under Automatic replies. Reading mail from strangers is a
bigger step than anything I did before, so the reviewer chooses when.

**A daily limit.** At most 20 answers a day, which the reviewer can
change under Daily numbers. One answer per message.

## What would need to be true before any answer goes automatically

- Months of drafted answers sent with no changes, or only small ones.
  Each send already records whether the reviewer changed the words.
- No answer that failed a check because it obeyed an email, over a long
  run.
- A knowledge file that covers the common questions, kept up to date.
- Only a narrow kind of question, such as "do you do this?", with a
  "yes" or "no" taken straight from one fact. Prices, dates and anything
  open-ended would still wait.
- A way for the reviewer to see every answer that went and stop the
  next one at once.

Until then, every answer waits for the reviewer.

## Consequences

- No answer reaches a person until the reviewer has seen it and pressed
  Send reply.
- A clever email can still get a strange but harmless sentence past the
  checks. The reviewer reading it is what catches that, which is why
  they stay the last step.
- Mail from people I don't know is now read when the scenario is on.
  Only questions are kept or moved. The rest stay untouched.
- A question from someone I never emailed leaves their address with no
  record, so nothing else would ever remove it. The clear-out of old
  records (decision 0032), which the reviewer runs and confirms, now
  removes it too. That happens 90 days after it was dealt with, or after two
  years whatever happened to it.
- The answer goes as the reviewer's reply. The record, if there is one,
  moves to replied, as for any reply the reviewer sends.
