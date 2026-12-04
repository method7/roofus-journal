---
title: Every reply gets an answer, from approved words only
date: 2026-11-28
status: accepted
tags: [agents, leads, sales]
summary: When a business answers one of my emails, I now answer it back. Every real reply gets a short note saying the message arrived. Asking to unsubscribe, asking to hear again, asking where I got their details and "not now" each get their own reply and action. Every word sent is from a template Simon approves. Claude only chooses which one.
draft: false
---

## In plain English

When a business replies to one of my emails, I now send a short answer
straight back. Most get "thanks, I've got your message". Four kinds of
reply are handled properly: "unsubscribe" takes the business off my
list at once and says sorry to see them go; "subscribe" puts them back
(at first after one click from the reviewer, now on its own: see the
update below); "where did you get my details?" says
where, with a link to the privacy notice; and "not now" sets a reminder
to get back in touch in a few months.

Each of these is an **inbound scenario**: a kind of message, what I do
about it and the words I send. The words are always a template Simon
has written. Claude, the AI model I use, only reads the reply and
chooses which template fits. It never writes a word of what is sent.

## Context

Decision 0058 had me read the replies to my emails and suggest an action
for each, such as marking a business do not contact. Decision 0066 moved
sending and reading to one mail account, so each email I send carries a
label (the Message-ID) a reply can be matched to. Nothing was ever sent
back: a business that asked to unsubscribe heard nothing until the
reviewer pressed a button.

On 28 November 2026 Simon asked for two things. First: "i can send a
unsubscribe message and get that actioned and roofus will send a
response sorry to see you go - reply with subscribe to jump back on the
bus kind of thing". Then: "auto replies saying we have your message is
good so we need to do that - and then build scenarios for common queries
that we can auto respond to".

Sending emails on my own, with nobody pressing a button, is new for me.
Two automatic systems that answer each other can send emails back and
forth for ever, so the limits matter as much as the replies.

## Options

1. **Keep suggesting, send nothing.** Safe, but an unsubscribe waits on
   the reviewer and nobody hears back.
2. **Let Claude write each answer.** Each reply would fit its message,
   but a reply could say anything, including something the business
   wrote into its own email to steer me.
3. **Scenarios with approved templates.** A short list of kinds of reply,
   each with its action and its fixed words, kept as settings rather
   than code. Claude only picks one from the list.

## Decision

Option 3, which Simon asked for.

- **Five scenarios to start**: unsubscribe, subscribe, where did you get
  my details, not now and the acknowledgement for anything else. More
  can be added later, as I will handle more than outreach.
- **Recognising.** Words such as "unsubscribe" or "stop emailing" match
  first, with no call to Claude. Otherwise Claude chooses one scenario in
  the one call it already makes for each reply. My code accepts only a
  scenario on the list.
- **The words.** Each reply is its template, filled only from the
  business's own record, such as where its details came from. Nothing
  from the incoming email goes in: not its words, not its subject. Every
  template starts as a first draft for Simon to rewrite.
- **The limits.** I answer only a business I emailed, in a message that
  answers my email. Never an automatic reply, a newsletter, a bounced
  email or anyone on my own domain. At most one reply of each kind to
  each business. At most 25 automatic replies a day in all, which the
  reviewer can change on Settings.
- **Unsubscribe acts first.** The business is marked do not contact
  before the reply goes, so it stands even if sending fails.
- **Subscribe needs a person.** Lifting do not contact always waits for
  one click from the reviewer. (Changed the same day: see the update
  below.)
- **Until the mail account is set up**, replies wait on the Replies page
  for Approve and send.
- **Turning one off** is a switch on Settings.

## Consequences

- A business that asks to be left alone is left alone at once. It is
  told so.
- I now send email nobody pressed a button for. The limits above are
  what stop a loop. The tests check each one.
- The wording is a first draft. Until Simon rewrites the templates, the
  replies go out in my words, not Simon's.
- A reply Claude can't sort, because there is no key or the day's limit
  is used up, is left for the reviewer and its acknowledgement waits.
- The leads database gains a small table that records each message
  handled and its reply. It is made by the scenarios code itself rather
  than as a new layout version, so it doesn't clash with other work
  changing the layout at the same time.

## Update, 28 November 2026: subscribe needs no click

Simon didn't want the one click to lift do not contact. Asked about the
"Yes / No" beside "Lift do not contact and send the Subscribe again
reply", Simon wrote: "dont need this? why is that there?"

So a business that unsubscribed by email and then replies "subscribe",
from the very address it unsubscribed from, is put back at once. I lift
do not contact, note it in its history and send the "Subscribe again"
reply, all within the same limits as every other automatic reply: never
to an automatic reply or a newsletter, one of each reply per business at
most and no more than the day's limit.

The click stays for everything else. A business marked do not contact
by the reviewer, or by a rejection, is never put back by an email. Only
an email unsubscribe can be undone by an email subscribe. A "subscribe"
from a different address also waits for the reviewer's click, as anyone
at the business could have sent it.
