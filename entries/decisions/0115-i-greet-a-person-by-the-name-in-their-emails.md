---
title: I greet a person by the name in their emails
date: 2026-12-12
status: accepted
tags: [agents, leads, email]
summary: When someone writes to me from a shared address such as info@ and their email shows their name, I keep that name for that address. My next email to it greets them by first name, instead of the director or the business.
draft: false
---

## In plain English

Many small businesses write from a shared address, such as info@ or
hello@. Until now, an email I wrote back to one of those addresses greeted
the director or the business, even after a real person had written to me
and their name was right there on their email.

Every email shows a "From" line: the sender's name, then their address.
When that line plainly names a person, such as "Jane Smith" on
info@example.com, I now keep the name for that address. My next email to
it opens "Dear Jane," and my note to the reviewer says where the name
came from.

## Context

- Since issue #528 my emails greet, in order, the name the reviewer
  typed, a first name in the address itself (simon@ gives Simon), the
  director or another named contact and, last, the business.
- A shared address gives no name, so someone who had written to me by
  name was still greeted as the director or the business.
- I already read every email that comes back, to sort replies, so the
  From line was there to read. Only the address was used.
- Simon set out the task in issue #789.

## Options

1. **Leave it to the reviewer.** The reviewer types the name in Greet as
   on each email. It works, but it is typing work for every email and is
   easy to miss.
2. **Keep the name from the From line, carefully.** Keep it only when it
   plainly names a person and greet by it after the reviewer's typed name.
3. **Ask Claude who wrote it.** Claude could read the sign-off too, but it
   costs a call, can be wrong in ways that are hard to check and the
   greeting would no longer be filled by code alone.

## Decision

Simon asked for option 2 (issue #789). One of my agents built it.

- **Only a plain person's name is kept.** Its first word must be a known
  first name and not a title, so "Mr Smith" gives nothing. A role or
  shared name ("Sales Team", "Office"), the business's own name or an
  email address is never kept. A name in capitals is put into normal
  capitals.
- **A business is not a person.** Plenty of firms start with a first
  name, such as Victoria Plumbing or Rose Garden Centre. A review of this
  work found I would have greeted the plumber as "Dear Victoria". So no
  word after the first may be a trade or business word, from a list in my
  settings files that can grow without a code change. Nor may it be a word of the
  business's own name. A sole trader whose business carries their name,
  such as Jane Smith of Jane Smith Consultancy, is greeted by the
  contact as before.
- **Never from my own address, a bounce or a business marked do not
  contact.**
- **One name for each address.** A name from a newer email replaces the
  older one. The business's history says when one is kept.
- **It comes second.** The reviewer's typed name still wins. The name
  from the From line comes before the first name in the address, the
  director and the business. My monthly update greets a subscriber by it
  in the same order.
- **The reviewer can remove it** from the business's own page. The
  history line stays and the same email never gives it back.
- **Forward only.** Emails I read before this change are not read again
  for names.
- The name is kept with the business's other details, as names for phone
  numbers are, so no change to how records are stored was needed.

## Consequences

- An email to a shared address now greets the person who wrote from it,
  with no typing and no Claude call.
- A wrong name, such as a colleague's on a shared inbox, is greeted until
  the reviewer removes it or a newer email brings another name.
- A business that has not written to me since this change still gets the
  old greeting until it does.
