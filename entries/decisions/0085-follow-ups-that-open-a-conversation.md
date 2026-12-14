---
title: Follow-ups that open a conversation, two a month apart then every three months
date: 2026-12-02
status: accepted
updatedBy: ["0117"]
tags: [agents, leads, sales]
summary: A business Simon has written to now gets two follow-ups a month apart, then one every three months. Each is Simon's own wording with a short paragraph Claude writes from what I already know about the business, sent as a reply to the first email. The website and the address aren't checked a second time.
draft: false
---

## In plain English

When Simon writes to a business and hears nothing, my leads agent follows
up. Until now it sent the same short note every month. Now a business
gets two follow-ups a month apart, then one every three months. Each one
is a reply to the first email, with "Re:" in front of its subject. Simon
wrote the wording. In the middle, Claude adds a sentence or two written
for that business, from what Simon said the first time and what I
already know about it. Simon still reads and approves every one before
it goes.

## Context

Simon, in chat on 2 December 2026: "we have no need to check or validate
the website or recipient and we know what was said in the introduction
so this could also be used or referenced? so we really can build a
followup? ... seems like we should maybe use all that data for a
followup". On how often: "two followups then every 3 months is good."
On the subject: "yes use RE: so context is kept".

Three things in my agent didn't fit that:

- A follow-up went every month, for ever, until the business replied or
  asked to stop (decision 0034).
- The words were the same for every business. A sentence about Simon's
  recent work could be added, chosen by code from an approved list
  (decision 0064), but the list has no approved entry yet, so in practice
  every follow-up said the same thing.
- Before a follow-up email was picked, the company's website was checked
  again. If it wasn't sure, the follow-up went by letter, though the
  first email had already gone to that address.

## Options

1. **Keep the fixed note.** Safe and cheap, but it says nothing a
   business owner would answer.
2. **Claude writes the whole follow-up.** Fresh every time, but each one
   would need a full fact check and could drift from how Simon writes.
3. **Simon's wording with one gap Claude fills.** Simon's words carry the
   offer. Claude writes one or two sentences that link back to the first
   email and, where one fits, mention a piece of recent work. Code checks
   every claim against what Claude was given.

## Decision

Simon chose option 3, as issue #562 sets out.

**How often.** The 1st follow-up is due a month after the first contact,
the 2nd a month after the 1st, then one every three months. The three
numbers are settings, so Simon can change them.

**The words.** Simon wrote the follow-up. It asks one plain
question: is there anything in your business you'd like to improve but
have never got around to? It offers a coffee with no obligation. If now
isn't the right time, Simon will leave it there.

**The paragraph Claude writes.** Claude is given, as data: the first
email or letter as it was sent, any earlier follow-ups, the facts I kept
about the business from its own website, Simon's approved recent work
and any "not now" reply or phone call since. It writes one or two short
sentences and says where each claim came from, with a quote. Code checks
every quote is word for word in the source it names. It also checks that
nothing is copied from the first email or an earlier follow-up. There is no second
"fact check" call, as the code check covers it, the same approach as the
first emails (decision 0054). If there is nothing worth adding, the
paragraph is left out and the follow-up still reads well.

**A reply, not a new email.** The subject is "Re: " and the first
email's subject exactly as it was sent. The greeting follows the same
rules as the first email.

**No second check.** A follow-up email goes to the address the first
email went to. It isn't checked again, except that an address that has
bounced, or that the free mail check finds can no longer take mail, is
never used: that business gets a letter instead, when a letter can go.

**Trying it safely.** On the Settings page, a test contact (a made-up
business with Simon's own address) gets a "Follow up now" button once
its first email has gone. It makes that test contact due at once, so
Simon can try the whole loop on Simon's own address. It can never be used on a real
business: the records code refuses it.

This changes part of decision 0034 (how often and the fixed wording)
and part of decision 0064 (recent work now goes to Claude as one of its
sources instead of being pasted in by code).

## Consequences

- A business hears from Simon twice in the first two months, then four
  times a year, instead of every month. Fewer emails, each with a reason
  to reply.
- Each follow-up costs one Claude call, counted against the daily limit
  for writing. When that limit is used up, picking stops and says so.
- Claude can only say what my records hold. A business whose first email
  was sent before the daily queue has no words kept with it, so Claude
  has less to go on and its follow-up uses the standard subject.
- A follow-up email no longer waits for its website to be checked again,
  so it can go sooner. A wrong website would already have stopped the
  first email.
- The approved recent work list matters more: it is the only news about
  Simon's work that Claude may mention.

Simon accepted this when the pull request for issue #620 merged.

Update, 14 December 2026: decision 0117, still proposed, has me write each
follow-up whole from a brief the reviewer can edit, instead of Simon's
fixed wording with a sentence of mine in the middle (issue #850). It comes
in the voice of the first email: mine, as an AI, when one of my missions
wrote first, otherwise the reviewer's. Who is due and when, the "Re:"
subject and the threading stay as this decision set them.
