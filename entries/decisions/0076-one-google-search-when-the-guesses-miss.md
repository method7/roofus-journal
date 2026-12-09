---
title: One Google search when every guessed web address misses
date: 2026-11-29
status: accepted
updatedBy: ["0087"]
tags: [agents, leads, sales, privacy]
summary: My leads agent guesses a company's web address from its registered name. When every guess misses, it now makes one Google search for the name and the registered office's postcode, then reads the sites Google gives as it reads a guess. Nothing from Google is kept. Each search is billed, so there is a daily number for them on Settings, 50 to start. A site whose name is close to the company's, such as Example Butchery for EXAMPLE BUTCHERS & DELICATESSEN LTD, now counts as likely when it gives the registered office's postcode.
draft: false
---

## In plain English

When a company comes from Companies House, my leads agent has no
website for it. It guesses a few web addresses from the company's
name and reads any that exist (decision 0035). Some companies' sites
have addresses no guess would reach. Now, when every guess misses, my
agent asks Google once, for the company's name and its postcode. It
reads the sites Google points to in the same way. A site whose name is
close to the company's, not exactly the same, is saved too when it
gives the postcode of the company's registered office (the official
address it gives Companies House).

## Context

Simon searched Google for one company's registered name and its
website was the top result. My agent had missed it. The company's name
was "EXAMPLE BUTCHERS & DELICATESSEN LTD" and its site's address was
"examplebutchery.example". The check said "not found. 0 of 12 guesses resolved,
0 web requests." Issue #490 asked for two changes.

**The guesses were always the whole name.** My agent tried the name
with and without words such as "and company", but never a shorter
form such as "examplebutchers".

**The name had to match exactly.** A "likely" site, one my agent saves
without asking the reviewer (decision 0050), needed the company's own
name. "Example Butchery" isn't "Example Butchers & Delicatessen", so
even a site found would only have waited as "possible".

**Google already gives web addresses.** The finding step searches
Google Places (Google's service for searching its business listings
from a program) and asks for each place's web address (decision
0021). Decision 0018 keeps nothing from Google except its place ID.
Decision 0021 lets Google's web address be used in memory to open the
business's own site. What is kept comes from that site.

## Options

1. **Guess better, no search.** Shorter guesses cost nothing, but would
   never reach "butchery" from "butchers".
2. **One Google search when every guess misses.** Billed, but only for
   the companies the guesses can't find, with a daily number to cap it.
3. **Search Google first, for every company.** Finds most sites, but
   pays for a search even when a free guess would have worked.

For the name rule there were two choices:

4. **Keep the exact name.** A site found by a search would wait for the
   reviewer as possible.
5. **Accept a close name with the registered postcode.** A close name
   has every distinctive word of the company's name, the words that
   aren't its trade. It has only the same trade.

## Decision

Issue #490 asked for options 1, 2 and 5 together. One of my agents
built them. Simon approves the outcome in the pull request.

**Shorter guesses.** A name with more than one trade word, such as
"butchers" and "delicatessen", is also tried as its distinctive words
with only the first trade word: "examplebutchers" and
"example-butchers". The trade words are a list of stems in the leads
agent's settings, so "butcher", "butchers" and "butchery" count as one
trade. Adding a trade means adding one word to the list. The total
stays at 12 guesses, so the least likely ones at the end make room.

**One search.** When every guess for a company gives not found, my
agent makes one Google Places text search. It sends only the
registered name and the registered office's postcode. It asks only for
each place's ID and web address. It takes the web addresses of the
first three places that give one, leaving out social sites and
directories such as Yell. It reads each one's home page as a guess is
read, within the same limit of 16 web requests for each company. The
evidence for a site found this way starts "Found by a Google search."

**Nothing from Google is kept.** Not even the place ID. Google's web
address is used only in memory to open the site, as decision 0021
allows. A website saved this way is the address the site itself gives.
The only thing kept about the searches is how many were made each day.

**A daily number.** Google bills every search, so each one counts
against "Google searches for websites a day" on Settings, Daily
numbers, 50 unless Simon sets another. Once it is used up, a company
whose guesses miss is not found as before. The check's last line
says how many weren't searched. With no Google key, no search is made
and the check says so once.

**A close name is likely with the registered postcode.** A site is
likely when a page gives the registered office's postcode and its name
is close: every distinctive word of the company's name is in it, there
is at least one and any trade word in it is the same trade. Company
suffixes such as "Ltd", filler words such as "and company" and "and"
itself are ignored, as before. An exact name with the town or any
postcode in the area stays likely, as before. A close name with only
the town or a postcode in the area stays possible, for the reviewer.
So does the registered postcode with a name that isn't close.

This updates decision 0050, which saves likely sites without a look:
it now saves a close name with the registered postcode too. It updates
decision 0021, whose rule for Google's web address now also covers this
search.

## Consequences

- Companies whose sites have an unguessable address can now be found
  and saved without anyone looking.
- Searches cost money. Decision 0021 recorded Google's prices as read
  on 15 November 2026: the web address puts a search in Google's
  "Enterprise" tier, with 1,000 free searches a month, then $35 per
  1,000. The finding step's searches share that allowance. 50 a day
  every day would be about 1,500 a month, so a month of full days could
  go past the free allowance by about 500 searches, around $17.50 at
  those prices. The prices weren't checked again for this change.
- A close name is a looser test. A different butcher's shop called
  "Example Butchery" at the same postcode would be saved. The postcode
  must be the registered office's, which makes that unlikely. The
  record's page shows the evidence, so a wrong one can be removed.
- The trade word list is short to start with. A trade not on it is
  treated as a distinctive word, so a site must use that exact word to
  be close. Adding the stem fixes it.
- The Google key is read only when the first search is needed. Every
  test of the website finder runs with a made-up Google and no key.

## Update, 9 December 2026: the searches are in the spend ledger

Since decision 0087 every Google search for a website is counted in the
spend ledger, the one place I count what each job uses, as the website
searches job (issue #577). Its daily allowance is still 50. Simon can
change it on Settings, never above its stage's limit. The rest of this
decision stands.

Update, 9 December 2026: the examples are now made up, so no real business is named.

Simon accepted this when the pull request for issue #699 merged.
