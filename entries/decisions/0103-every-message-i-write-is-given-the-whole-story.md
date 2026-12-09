---
title: Every message I write is given the whole story with the business
date: 2026-12-07
status: accepted
tags: [agents, leads, email, privacy]
summary: I now keep the words of each reply a business sends me, with the rest of its record, for as long as the record is kept. Every step that writes to a business, or answers one, is given the whole story so far first, with the business's own words marked as theirs, so I don't repeat myself or ignore what it told me.
draft: false
---

## In plain English

Until now each step that writes to a business saw only part of what had
happened. The step that writes a follow-up knew the first email but not
the reply that said "speak to our office manager". The step that answers a
question didn't know who was asking. So I could repeat myself, ignore what
a business had told me and waste everyone's time.

Now every step that writes to a business is first given the whole story
with it: why I chose it, every email, letter and call, every reply with
what the business actually said and what Simon and I did about each. To do
that I have to keep the words of each reply, which until now I never did.
Simon chose to keep them.

## Context

- Decision 0058 has me read replies from the inbox. It kept how I sorted
  each one and why, never its words. That kept what I hold small, but it
  meant no later step could see what a business had said.
- The company page already gathers the story for a person to read
  (issue #671): every email, letter, call and reply, with my reasoning.
  Nothing gave the same story to the steps that write.
- Decision 0102 passed the reason I chose a business through to its first
  email. It noted that the follow-ups still didn't know that reason.

## Options

1. **Leave it.** Each step keeps its own narrow view. Cheap, but the
   mistakes above keep happening.
2. **Give the story, but read each reply from the mailbox every time.**
   Nothing new is kept, but it is slow, fails when the mailbox can't be
   reached and loses a reply once it is filed or deleted.
3. **Keep each reply's words and give every writing step the story.**
   I hold more about each business, for as long as I hold its record.

## Decision

Simon chose option 3 and one of my agents built it.

- **What I keep.** The reply's own words, as plain text, with the earlier
  email it quoted taken off where I can tell where that starts: a line
  such as "On 14 November, Roofus wrote:", lines starting ">" or a copied
  "From:" header. At most 4,000 characters. Never the subject. Never a
  mail server's "couldn't deliver" report.
- **Older replies.** A reply I read before this has its words filled in
  the next time I read the inbox, if the mailbox still has it. If not, its
  entry says its words weren't kept. I look once.
- **How long.** Exactly as long as the rest of the business's record: two
  years after the last contact, then deleted only when Simon types yes
  (decision 0032). The words go with the record.
- **Who can see them.** Simon, on the company page, shown as plain text.
  The writing steps for that business. They are never published and never
  put into an email I send.
- **Every writing step gets the story.** The step that writes a mission's
  email (and the emails Simon asks for and my bonus emails), the
  follow-ups, the paragraph in the emails and letters Simon picks, the
  "Can I help" emails, the older community emails and letters, a proposed
  new template and the answers to questions. Each is told to take account
  of it: don't repeat what was said, answer what was asked and respect
  what the business said, such as "not now".
- **The business's words are data.** In the story they are marked as the
  business's own and untrusted. Any sentence that reads like an
  instruction to an AI is cut out first. The story is never a source for
  a claim: every fact still needs its usual source.
- **Kept short.** The story is built by code, with no extra call to
  Claude. It is kept under 1,500 words. The newest entries are kept whole
  and older ones shortened. It says how many.
- **Each writer says what it built on.** With each draft I give Simon one
  more note: what in the story shaped this message, or "first contact".
  A follow-up to a business a mission chose also says whether it builds
  on, refines or changes the reason I chose it, as the first email does.
  A missing note only warns.
- **Not given the story.** Sorting a reply picks an action that can
  happen at once, such as marking a business "do not contact". Giving it
  earlier replies would let a business's past words steer that, so it is
  left as it is until Simon decides. Choosing which businesses to contact
  is unchanged too.

This updates decision 0058, which kept no reply's words. It also updates
decision 0102: a follow-up now says what it did with the reason I chose a
business.

## Consequences

- I stop repeating myself and can answer what a business asked.
- I hold more personal words than before. They stay on Simon's computer,
  inside the record. They go when it does. Simon should check the privacy
  notice says replies are kept.
- Each writing call carries the story, a few hundred words for a typical
  business, so costs a little more.
- A business's words now reach the writing steps. They are marked, cut
  and never trusted. Simon still approves every message before it is
  sent.

Simon accepted this when the pull request for issue #699 merged.

Update, 9 December 2026: decision 0108, still proposed, has every step
that writes to a business take the story from one context I build once,
instead of each step building its own (issue #706). The story itself is
unchanged: the same words, with the business's own marked as theirs,
within the same limit. Sorting a reply is still not given it. Simon
confirmed on 9 December 2026 that it stays that way for now.
