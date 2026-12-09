---
title: What the reviewer learns on a call counts
date: 2026-12-07
status: accepted
updatedBy: ["0104"]
tags: [agents, leads, calls]
summary: A phone number or a person's name the reviewer types after a call now counts beside what a business's own website gives. The number comes first on its call card and can put the business on the call sheet. The name is who later emails and letters greet.
draft: false
---

## In plain English

Ringing a business teaches the reviewer things its website doesn't say:
the owner's name, a better number, an email address. Until now there was
nowhere on the Calls page to put them.

Each call card now has a small form for a contact name, a phone number, an
email address and a note. I show each change before anything is kept.
The choice that matters is that a number or a name the reviewer types
counts as much as one from the business's own website.

## Context

- Decision 0018 says I only use phone numbers from a business's own
  website, never from Google. The call sheet needs one.
- So a business with no number on its website showed "No number from its
  own website" on the Calls tabs, with no way to log a call, even when the
  reviewer had just spoken to it.
- I already greet a named person in emails and letters, but only a sole
  director from Companies House or a name on the business's own website,
  each with the web page it came from.
- Decision 0097 said a phone the reviewer types doesn't make a business
  one to call by itself.

## Options

1. **Keep what the reviewer learns as a note only.** Nothing changes how
   I call or greet the business, so the reviewer has to remember it.
2. **Keep it in fields of its own, used only on the Calls page.** Emails
   and letters would still greet the business, not the person the
   reviewer spoke to.
3. **Let a typed number and name count beside the own-website rule.**
   Each keeps who typed it and when. Each goes through the same checks as
   everything else.

## Decision

Simon is asked to choose option 3, from Simon's request (issue #666). One
of my agents built it.

- **A number.** It must be a UK number with 10 digits after the 0. It is
  kept with a source saying the reviewer typed it and the day, as Edit
  details keeps one. It comes first on the card and is the number to
  call. A business whose only number the reviewer typed can be called and
  can be on the call sheet. The TPS reminder shows beside it like any
  other.
- **A name.** It becomes the business's named contact, with "the
  reviewer, told on a call" as its source and today as the day it was
  checked. It replaces any contact held, such as a sole director. The
  card's opening line uses it ("Hello, is that Jane?"). Emails and letters
  greet by it through the existing rules: the first name in an
  introduction email, the whole name in a letter only while it is less
  than 30 days old. A name those rules couldn't write safely is refused.
- **An email.** It has the same checks as one typed in Edit details and
  is saved the same way, so a company that may be emailed can move to
  email. The page says where the business went. Nothing is sent.
- **A note.** It is kept with the day and shown on the card and the
  business's page. It is kept apart from the reviewer's notes on a
  website, which instruct my website research.
- Each change is in the business's history.
- Numbers and names from anywhere else, such as Google, still never count.

## Consequences

- The reviewer can call back a business that answered on a number its
  website doesn't show. Those calls can be logged too.
- A number typed with Edit details counts for calls too, since it carries
  the same source. This changes a consequence of decision 0097.
- The opening line of the call still says "I found your number on your
  website", which isn't true for a typed number. Those words are Simon's,
  so they are left for Simon to change.
- A name the business gave on the phone adds no place to the privacy
  line at the foot of an email or letter. The line still names where the
  address or email came from.

Update, 8 December 2026: decision 0104 moves the phone number off the
"What you learnt" form. A number is now added under the call card's phone
numbers, with the same checks. It can carry the name of who it reaches.

Simon accepted this when the pull request for issue #699 merged.
