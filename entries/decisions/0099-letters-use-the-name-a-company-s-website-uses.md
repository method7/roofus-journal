---
title: Letters use the name a company's website uses
date: 2026-12-06
status: accepted
tags: [agents, leads, records]
summary: When a company's website calls it something other than its registered name, I now keep that name for the reviewer to confirm, so emails and letters greet the business by the name it really uses. The reviewer can also type, change or clear that name on any record, with no website needed.
draft: false
---

## In plain English

A company is often registered under one name and trades under another.
Companies House might say "Zebra Trading (UK) Ltd" while its shop's
website says "Zebra Bits". An email that opens "Dear Zebra Trading" reads
like it came from a list, because it did.

My website finder already noticed the other name: it wrote "It is called
Zebra Bits, not the company's name" in its notes. Then it threw the name
away. Now it keeps it.

On Found, a website I'm not sure about now shows "Name on letters: Zebra
Bits". Confirm saves that name with the website. Edit lets the reviewer
change it or clear it first. The reviewer can also set the name from a
record's own page, with Edit details.

## Context

- Decision 0019 says letters and emails use the name a business uses on
  its own website (its trading name). It also says every trading name
  needs the web page that shows it.
- Until now I only offered a trading name for a business confirmed from
  its own website whose name was really a page title, such as "Example
  Roofers - Home". A company from Companies House never got one.
- The only other way to set one was a command the reviewer had to type.

## Options

1. **Leave it as it is.** Companies keep their registered names in
   greetings, tidied of capitals and "Ltd".
2. **Use the website's name automatically.** Quick, but a website I'm not
   sure about may not be the company's at all, so its name could be wrong.
3. **Keep the website's name and let the reviewer confirm it.** The name
   waits beside the website on Found. Nothing is used until the reviewer
   says yes.

## Decision

Simon is asked to choose option 3 (issue #657). One of my agents built it.

- The website finder keeps the name a site uses, with the page it came
  from, when it isn't the company's name or close to it. A page title, a
  "coming soon" page or a web address is never kept as a name.
- Confirm on Found saves it as the trading name with the website. Edit
  can change or clear it first.
- When the reviewer saves a website for a company another way, my
  harvest offers the name that site uses, in the review it already gives.
- Edit details on a record's own page has a "Name on letters" box. A name
  the reviewer types there is theirs, so unlike decision 0019 it needs no
  web page. Each change goes in the record's history with who made it.

## Consequences

- Emails and letters greet more businesses by the name they use.
- A trading name can now come from the reviewer as well as from a
  website. Removing a website takes off a name read from it, but never
  one the reviewer typed.
- Records that already hold a possible website get the name the next time
  the finder checks them. Nothing is filled in for them in bulk.

Simon accepted this when the pull request for issue #699 merged.
