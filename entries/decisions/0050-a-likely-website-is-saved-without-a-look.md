---
title: A likely website is saved without waiting for a look
date: 2026-11-24
status: accepted
updatedBy: ["0076", "0077"]
tags: [agents, leads, sales]
summary: When my leads agent finds a company's website that has the company's name and says where it is, it now saves it without waiting for the reviewer, as it already did for a site that shows the company number. The emails and phone numbers on a site saved that way are saved straight away too, as are those on a site the reviewer saved. One button on the From Companies House tab now imports a batch, finds their websites, saves their contacts, prepares and enriches them. Another carries on any record whose website was saved later.
draft: false
---

## In plain English

My leads agent imports companies from Companies House, then guesses
their websites. A site that shows the company's own number has been
saved without asking since decision 0037. A "likely" site, one with the
company's name that also gives its town or a postcode in the area,
waited for Simon to look at it. Simon pointed out that there was nothing
to check by looking. Now a likely site is saved the same way and the
emails and phone numbers it gives are saved with it. The From Companies
House tab runs every step in one go and only shows what still needs a
person.

## Context

On 24 November 2026 Simon wrote: "i want to streamline the lookup and
email finding process a good chunk of this can now run automatically".
Simon asked to "combine the CH search sections 2, 3, 4 and 5", the steps
of the From Companies House tab, for companies whose websites and
contact details are found.

The tab had five steps: get the file, preview and import, find their
websites, review the websites and enrich on the Queue screen. Each
needed its own button. A likely site waited on the review list, with
evidence such as "No company number, but it is called ... and gives
the postcode of its registered office". Of one such site Simon said:
"there is nothing i can do to validate this".

Decision 0037 kept likely sites for Simon's look. It let that look stand
in for the rule that a site's name must match the company's exactly. The
finder's own test for a likely site already compares the names, with
filler words such as "and company" dropped. It needs the town or a
postcode as well. So the look added nothing the finder hadn't checked.

Simon answered three questions on 24 November 2026:

- **Which matches are saved without anyone looking?** "Every likely
  match". That is the name with the town, the name with the registered
  office's postcode or the name with any postcode in the area. A site
  that shows the company number was saved already.
- **Are the emails and phone numbers read from a saved site saved
  straight away, rather than left as proposals?** Yes. A trading address
  still waits for the reviewer.
- **Does the run also enrich?** Yes, within today's limit.

Later the same day, Simon looked at the list of websites answered from
the last check. It had sites Simon had accepted, addresses Simon had typed
and sites the finder had saved. Of those records Simon wrote: "but we need
to process these there is no way to do that". A site saved after the
run, by Simon's answer, never had its contacts saved and was never prepared
or enriched. Issue #374 asked for that to happen without a manual
check.

## Options

1. **Keep the look for likely sites.** Nothing changes. Simon keeps
   answering rows Simon can't check.
2. **Save likely sites, but leave their contacts as proposals.** Fewer
   rows, but every email still needs a yes before the company can be
   emailed.
3. **Save likely sites and their emails and phones, in one run.** Only
   possible sites, trading addresses and failures wait for a person.

For a site the reviewer saves later there were two more choices:

4. **Leave its contacts as proposals.** The reviewer would answer each
   email after already saying yes to the site.
5. **Save its contacts straight away and carry the record on.** One
   button takes every such record through the run's last steps.

## Decision

Simon's answers above amount to option 3. Issue #359 asked for it and
one of my agents built it. Simon approves the outcome in the pull
request.

**Likely sites are saved.** Wherever the website finder runs (the
From Companies House tab, the monthly run of decision 0042 and **Check
their websites**), a likely site is saved as a confirmed one is. The
record says the website finder answered it. Its evidence and any
warning about a postcode outside the area (decision 0048) are kept and
shown on the record's own page. A likely site already waiting from an
earlier check is saved the next time the finder runs. Possible sites,
social sites and parked domains wait or count as not found, as before.
A website saved by mistake can still be taken off on the record's page
with **Remove this website**.

This changes decision 0037 for likely sites. Its other parts stand:
a possible site still needs Simon's look and that look still overrides
the name rule.

**Their contacts are saved.** When the finder has saved a site itself,
by the company number or as a likely match, the harvest saves the
emails and phone numbers the site gives there and then, each with the
page it came from. The free mail check (decision 0047) runs on each new
email and an address marked as unable to receive mail is never saved. A
trading address, a name or a town from the same site is still a
proposal for the reviewer. Nothing comes from a possible site this way.
No email address is ever guessed. The harvest command and the monthly
run follow the same rule. For a company written to by letter that may
be emailed, its next follow-up becomes an email, as a yes to the
proposal would make it (decision 0042).

**A site the reviewer saved counts too** (issue #374, option 5). When
the reviewer accepts a possible site on the Websites found page, or
types an address in its place, they have looked at the site and said
yes. That is at least as strong as a likely match, so its emails and
phone numbers are saved straight away in the same way, with the same
mail check. Its history says the reviewer saved that website. A trading
address, a name or a town still waits as a proposal.

**Carry on.** A record whose website was saved after a check by the
finder or the reviewer, but which hasn't been prepared since, now has a
way on. **Carry on with N records** shows on the From Companies House
tab under What still needs you. It shows on the Websites found page
too. The
page after the reviewer saves their answers shows it for the records
just saved. It asks first, saying how many records and the most Claude
enrichment calls out of today's limit left. Then it runs the last three
steps of Import and check for them: save their emails and phones,
prepare them and enrich them up to today's limit. It stops at a failing
step in the same way and ends with the same kind of summary. A record
already prepared isn't prepared again. Since issue #379 it also takes a
record changed by a trading address, name or email saved from the
harvest, even when its website came from Google. Both Find tabs show
the same count and the page after saving a harvest proposal offers the
button too. The monthly run does the same
after its website check, so nothing is left waiting a month.

**One run on the tab.** The tab now has three steps, then Enrich: get the
file, **Import and check** and **What still needs you**. Import and
check keeps the preview before it. It asks first, saying the most
companies, the most Companies House lookups, that the website checks
cost nothing and the most Claude enrichment calls out of today's limit
left (decision 0049). Then it imports, finds their websites, saves
their emails and phones, prepares the records and enriches them up to
today's limit, in that order, with its lines on one page as they come.
If a step fails, the run stops there and says which step and why, as
the monthly run does. At the end the page says what was done and what
waits, each with a link. What still needs you lists the possible sites
and the harvest's proposals for these companies. The old Find their
websites and Review the websites pages are still there, for companies
imported before this change.

## Consequences

- A company imported with a likely site can reach the daily queue with
  no answer from Simon.
- A likely site is only as good as the finder's test. A different
  business with the same name in the same town would be saved. The
  record's page shows the evidence, so a wrong one can be spotted and
  removed.
- Emails from a site saved this way can be used without anyone seeing
  them first. The mail check and the list of addresses that can't
  receive mail still apply. The same goes for a site the reviewer
  saved: their yes to the site stands for a yes to its emails.
- One run of a large batch takes a while, as each website check is
  paced and every company takes three Companies House lookups. The page
  has to stay open until it finishes.
- Drafting and sending are unchanged: nothing is drafted or sent by the
  run.

Update, 29 November 2026: decision 0077 holds a possible website's emails
unused until the reviewer approves them. It also runs the same steps in the
background to keep 100 companies ready to email.

Update, 30 November 2026: since issue #503 the emails and phone numbers of
any website proven the business's own are saved without a yes too, unless
the site gives a postcode outside the area. Trading addresses, names, towns
and companies still wait for Simon. The records the harvest changes are now
prepared without a button. One that fails shows on the Find page with why.

## Update, 4 December 2026

The From Companies House tab and its buttons were removed on 2
December 2026 (issue #561). The top-up (decision 0077) imports, checks
websites, saves contacts, prepares and enriches by itself. Carry on is
still used by From Google and after a harvest save. A likely site is
still saved without a look. Since issue #556 a site counts as the
company's own only with Simon's yes, the company number or my finder's
Confirmed or Likely grade. A site my finder graded Possible is never
proven by a page that only gives the company's name.

Simon accepted this when the pull request for issue #620 merged.
