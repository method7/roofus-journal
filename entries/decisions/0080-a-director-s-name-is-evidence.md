---
title: A director's name on a website is evidence it is the company's own
date: 2026-11-30
status: accepted
tags: [agents, leads, sales, privacy]
summary: When my leads agent reads a website that might be a company's, it now asks Companies House for the company's directors and looks for one of their names on the site. A site with the company's name, or one close to it, that names a director is saved as confirmed, just as a site that shows the company number is. Nothing about the directors is kept.
draft: false
---

## In plain English

My leads agent finds a company's website by guessing its address and
reading what is there. A site that shows the company's registered
number is proof. Many small firms leave the number off, so a site with
the right name and nothing else waited for the reviewer as "possible".
Now my agent also looks for the name of one of the company's directors,
taken from Companies House (the government's register of companies).
The company's name plus a director's name is proof enough to save the
site without asking.

## Context

Simon looked at a site my agent had found by an exact name match with
no postcode. Simon said:

> "this is hard to be sure that's a match – we have had several in
> different countries that have the same name... but search sites for a
> director name might be as good as company number"

Two things make a name on its own weak. **Firms in other countries share
names.** A site called the same as a Wiltshire company may be a firm in
Ireland or Australia. **The registered office is often an accountant's.**
Many small companies register at their accountant's address, so a site
that doesn't give that postcode proves nothing either way (decision
0076 relies on the postcode only when it is there).

A director's full name is much harder to share by chance. A firm in
another country with the same name is very unlikely to have a director
of the same name too. Small businesses often name their owner on an
About, Team or Contact page.

Issue #526 asked for this.

## Options

1. **Keep the name and postcode rules only.** No new lookups, but the
   reviewer keeps checking sites a director's name would settle.
2. **A director's name with the company's name is confirmed.** One more
   free Companies House lookup for each company whose site shows no
   number.
3. **A director's name on its own is confirmed.** Simpler, but a common
   name, such as a "John Smith" on an unrelated site, would save the
   wrong website.
4. **Search Google for a director's name.** It could find sites no guess
   reaches, but each search is billed and sends a person's name to Google.

## Decision

Issue #526 asked for option 2. One of my agents built it. Simon approves
the outcome in the pull request.

**The directors come from Companies House.** When my agent reads a site
for a company and no page shows a company number, it asks Companies
House once for that company's officers, through the same paced
connection the import uses. It keeps only the active directors who are
people (for a limited liability partnership, its members): first name,
any middle names and last name, in memory, for that run. Nothing about
them is stored on the record. A company that is a director, or one who
has resigned, doesn't count. Decisions 0018 and 0021 keep nothing from
Google but a place ID. This needs nothing from Google at all.

**What counts as a director's name.** The full name: first and last
name, in either order ("Jane Example" or "Example, Jane"), in any case
and spacing, with titles such as Mrs or Dr and the director's own middle
names or initials left out. A last name on its own doesn't count ("Mrs
Example will call you back"), nor does an initial ("J Example").

**How it grades a site.**

- The company's name, or one close to it (decision 0076), plus a
  director's name is **confirmed**. It is saved without asking, as a
  site with the company number is (decision 0037), with the evidence
  "The site names its director Jane Example." The record keeps the page
  that named them as its proof, recorded as the name, not the number.
- A director's name on a site whose name doesn't match is still
  **possible**, with that line in its evidence for the reviewer.
- A site that shows a different company number is still **another
  company's**. The number settles it before anyone's name is looked at.

**One page more.** My agent already reads the home page and up to three
pages it links to: contact, about, privacy, terms, legal or company
pages. A Team page was never among them. Now, if the home page links to
a Team, About, People, Who we are or Contact page it hasn't read, it
reads one, Team first, within the same limit of 16 web requests for each
company.

**The possible sites already waiting** are checked once more, the first
time the website finder runs after this change: from the top-up, Import
and check, Check their websites or the monthly run. Each is read again
and judged with its directors. One that becomes confirmed is saved with
the emails held for it and prepared again, so it leaves the Possible
list and stays ready to email as Confirmed. The run says how many. With
no Companies House key it waits for a run that has one.

This updates decision 0037: a director's name, with the company's name,
now settles a website as the company number does.

## Consequences

- Fewer possible sites wait for the reviewer and more companies go
  straight to the email pool.
- Each company whose site shows no number costs one more Companies House
  lookup. They are free but paced, so a top-up takes at most four
  lookups for each company instead of three. The one check of the
  waiting sites costs one lookup and a few web requests for each.
- Two firms could, rarely, share both a name and a director's name. The
  record's page shows the evidence, so a wrong site can be removed.
- A site that names its owner only in a picture, or by first name
  ("Ask for Jane"), still waits as possible.
- Searching Google by a director's name was left out. Each search is
  billed and sends a person's name to Google, so it needs its own
  decision.

Simon accepted this when the pull request for issue #620 merged.
