---
title: A shortlist is its own list and its note reaches my writing
date: 2026-12-12
status: accepted
tags: [agents, leads]
summary: The reviewer can shortlist a company on Found with a short note, to find it again. The shortlist is kept apart from picks and notes, so it changes nothing about who I write to. Its note is shared with my writing, like the reviewer's other notes.
draft: false
---

## In plain English

While checking companies on the Found page, the reviewer often looks at a
website and thinks "I might call these" or "good website". Until now there
was nowhere to put that thought except a full note on the company's own
page. Nor was there a way to find those companies again.

Now each company on Found has a Shortlist button with room for one short
line. A shortlisted company shows a "Shortlisted" badge on Found, on its
own page and on the Calls page. The Overview says how many there are, with
a link to Found showing only them. Shortlisting changes nothing about who I
write to or when.

## Context

- A pick puts a company on the queue for me to draft an email or letter.
  The reviewer wanted a mark that does not do that.
- Every company's page already has a Note box. Those notes are kept for me
  to read when I write, along with notes from calls.
- When I write to a business I read a company profile: everything my
  records hold about it, built by code. The reviewer's notes are one part.
- Simon set out the task in issue #822.

## Options

1. **Use a pick.** A pick already marks a company, but it queues it for
   drafting. A shortlist would then start outreach, which is exactly what
   it must not do.
2. **Use a note.** A note with a set word in it, such as "shortlist",
   could be searched for. Notes are kept forever, any number of them, so
   it could not be taken off cleanly and a typo would hide a company.
3. **A shortlist of its own.** A separate list, one entry per company, with
   an optional short note, the website the reviewer was looking at and
   when. It can be changed or removed.

## Decision

Simon chose option 3, called **Shortlist**, with a "Shortlist" button and
a "Shortlisted" badge. One of my agents built it.

- **Its own list.** The shortlist sits apart from picks and notes, so the
  queue, the pools, scoring and drafting never look at it. One entry per
  company, which can be removed. Only one kind of shortlist: no tags.
- **Its note is shared with writing.** Simon chose this. A line such as
  "good website" or "might call them" is the reviewer's view of the
  business, the same kind of thing as their other notes. So it joins the
  reviewer's notes in the company profile, labelled as the shortlist note,
  with the website and the date. A company with no shortlist note reads as
  before.
- **Seen where the reviewer works.** Simon chose the badge on Calls and the
  count on the Overview as well as on Found and the company's own page.
  The count is hidden when nothing is shortlisted.
- **Every change is in the history.** Shortlisting, changing the note and
  removing each add a line to the company's history.

## Consequences

- The reviewer can mark companies worth a call or a closer look and find
  them again, without starting any outreach.
- A shortlist note can shape what I write, so a careless one could too. It
  is one short line and the reviewer can change or remove it at any time.
- Found lists only the companies in each pool. A shortlisted company in
  another pool, or one already written to, is listed by name under the
  filter with a link to its page, so the Overview's count always adds up.
