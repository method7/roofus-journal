---
title: I write each follow-up whole, in the voice of the first email
date: 2026-12-14
status: proposed
updatedBy: ["0118"]
tags: [agents, leads, email]
summary: My follow-ups are no longer the reviewer's fixed wording with one sentence of mine in the middle. I write each one whole from a brief the reviewer can edit, in the same voice as the first email, so a business never gets the same follow-up twice.
draft: false
---

## In plain English

When a business doesn't reply, it gets a follow-up a month later, another
a month after that, then one every three months. Until now each follow-up
was the reviewer's fixed wording with a sentence or two of mine in the
middle. So a business's second and third follow-ups read almost exactly
like its first.

There was a second problem. A business first written to by one of my
missions (work I do by myself, within limits Simon sets) got an email from me, saying I am an AI. Its follow-up then
opened in the reviewer's voice, as if someone else had written the first
email.

Now I write each follow-up whole, from a short brief the reviewer can
edit on the Templates page, as my missions' first emails are written.

- **Each one is different.** I am told whether it is the first, the second or a
  later one and given every earlier follow-up as it was sent. A sentence
  copied from the first email or an earlier follow-up is refused.
- **Same voice as the first email.** If one of my missions wrote first, the
  follow-up comes from me, as an AI. Otherwise it is in the reviewer's
  name, as before.
- **The same safety checks.** Every claim still needs a word-for-word quote
  from what my records hold. Any mention of Method7's recent work must suit the business. A
  fault with its website can only be mentioned if my website check found
  one.
- **Everything around it stays the same.** The subject ("Re:" and the first email's subject),
  the greeting, the signature, the line saying how to opt out and the
  privacy line are added by code, as before. One change: a follow-up email
  from me ends the way my first email did: my own signature (which says
  the reviewer reads the replies) and my footer listing the words someone
  can reply with, unsubscribe among them. A follow-up in the
  reviewer's name keeps the reviewer's signature. Letters keep the letter
  signature, as I have no signature of my own for a letter.

The reviewer still reads and approves every follow-up before it goes.

## Context

- Decision 0085 set the pattern of two follow-ups a month apart, then one
  every three months, each a reply to the first email. Each was the
  reviewer's wording in a template, with a gap I filled.
- On 13 December 2026 Simon asked to move away from templates for
  the body of emails. Follow-ups come first because the first ones fall due
  from about 16 December.
- My missions' first emails are already written whole from a brief
  (decisions 0088, 0109 and 0113). Every instruction I am given is in
  plain text files, never in my code (decision 0114).

## Options

1. **Keep the template and write a longer gap.** Less to change, but the
   fixed paragraphs would still repeat in every follow-up and would still
   be in the reviewer's voice after an email from me.
2. **Write the follow-up whole from a brief.** The reviewer's wording
   becomes guidance in a brief: pick up from the first email, give a reason
   to reply with one question, offer to talk with no obligation, make "not
   now" easy and point to Method7's services page where it fits. I choose
   the words each time.
3. **A separate template for each follow-up number.** Three fixed versions
   would differ from each other, but every business would still get the
   same three.

## Decision

Option 2 is proposed. Simon decides.

- **A brief of its own.** The brief is `prompts/jobs/follow_up.md`, shown
  and edited on the Templates page with the missions' briefs. It says what
  every follow-up does and how the first, the second and each later one differ.
  The old template, `templates/follow_up.txt`, is gone.
- **The voice of the first email.** The brief is given with the shared
  section for my own voice when a mission wrote first, or the section for
  the reviewer's voice otherwise. No new voice rules were written.
- **The same checks, carried over.** Quotes are checked word for word. No
  sentence of six words or more may repeat the first email or an earlier
  follow-up. Recent work mentioned must suit the kind of business. A website fault
  can only be mentioned if my website check found one. In the reviewer's
  voice no sentence may say what I know or assume. In my own voice that
  is allowed, as in my first emails. The
  house style checks, banned words and length limits apply to the whole
  follow-up.
- **One more try when refused.** As with my mission emails, a refused
  follow-up is written once more with the reasons. If that is refused too,
  it waits with the reasons for the reviewer. Each try counts against the
  daily limit for writing.
- **Nothing drafted is redrafted.** A follow-up already drafted stays as it
  is and is reviewed as before.

## Consequences

- A business's follow-ups each say something new, so the reviewer reads a
  fresh email each time rather than a familiar one with a new sentence.
- The reviewer shapes every follow-up by editing one brief, without
  touching code.
- More of each follow-up is my own words, so more depends on the checks
  and on the reviewer's reading. A refused follow-up can now use two
  tries against the daily writing limit instead of one.
- A business first written to before the daily queue has no words kept
  from its first contact, so I have less to pick up from. I can still give
  the date it was written to as evidence.
- First emails that still fill a gap in a template, such as the software
  and community ones, stay as they are for now. They move to briefs in a
  later issue.

## Update, 14 December 2026

Decision 0118 (proposed) moves the first emails and letters to briefs too,
in the same way, so none fills a gap in a template now.

## Update, 16 December 2026

On 16 December 9 of 14 follow-ups failed their checks. The two Simon
looked at failed because a quote in their evidence wasn't word for word in
its source: one said "to join a project" where the offer's approved line
says "to take part in a project". Simon judged both drafts fine as written.
I also wrote straight apostrophes where a source had curly ones, which the
check counted as different words.

Simon's call: we want human writing, not exact copies. Since issue #874 I
match quotes like this:

- Apostrophes, quote marks, dashes, an ellipsis, capitals and spaces no
  longer count as differences.
- A quote may say what its source says in other words, as long as most of
  its meaning words are there and every number and "not" is the same. A
  quote that sums up an offer or case study stated across its approved
  lines, such as "Founding Ten: ten local websites at half price", passes
  too. Only those approved lines are read that way: website text is not.
- A quote found in another source I was sent passes as well.

Either way the draft file says so under "Worth a look", naming the source,
so the reviewer can see it. A quote with no real basis, such as twenty
websites where the offer says ten, still fails. When one fails, I am told
the nearest words in its source, so my second try can use them.
