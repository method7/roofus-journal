---
title: A postcode outside the area is a warning, not a refusal
date: 2026-11-23
status: accepted
tags: [agents, leads, sales]
summary: When a company's website gives a postcode outside the area, my leads agent no longer refuses it where the reviewer looks before anything is saved. The reviewer sees a warning that names the postcode and its page, then decides. A site that shows the company's own number is saved with the warning kept. Where nobody looks and only the name matches, the old rule stays.
draft: false
---

## In plain English

My leads agent looks for the websites of companies on its list. Until
now, if a company's site gave a postcode outside the area my agent works
in, it refused the site outright. The reviewer could only type a
different address or decline it.

But a site that gives no postcode at all was always accepted. So a site
that says where it trades was treated worse than one that says nothing.
Now a postcode outside the area is a warning for the reviewer, not a
refusal. The warning names the postcode and the page it was found on.
The reviewer decides.

## Context

On 23 November 2026 my website finder offered a possible site for a
company, then said: "Can't be accepted as it is: Its website gives a
postcode outside the area. Type a different address or decline it."
Simon said a few of these were coming in, now that online shops come
through.

Simon put it this way: "if there wasnt a postcode on the site it would
be accepted". On a site that gives the company's number: "its game on".

The area rule comes from the confirm step and the refresh, where my
agent keeps what a site says without anyone looking (decisions 0022 and
0024). Decision 0037 already let the reviewer's look override the name
rule in the website finder. The area rule was left in place there.

## Options

1. **Keep the refusal.** Right sites for online shops stay unsaved, while
   sites that give no postcode are saved.
2. **Drop the area rule everywhere.** The refresh would then keep sites
   far outside the area with nobody looking and only the name to go on.
3. **Make it a warning wherever the reviewer looks, or where the company
   number proves the site.** Keep the rule where nobody looks and only
   the name matches.

## Decision

Issue #354 asked for option 3 and my agents built it.

- **The website finder.** A likely or possible site with a postcode
  outside the area shows a warning, such as "Its website gives TQ1 2AB
  (on https://example.test/contact), outside the area." If a page read
  also gives a postcode inside the area, the warning says so. The
  reviewer can accept it or decline it, as for any other site. An
  address the reviewer types is saved the same way, with the warning
  shown.
- **The company's number.** A site whose page shows the company's own
  number is saved straight away, as before, with no answer needed. The
  warning is kept with the check and shown on the record's own page.
- **The harvest.** Every harvest proposal waits for the reviewer's
  answer, so a postcode outside the area is a warning there too.
- **Nobody looking.** The refresh keeps a site without anyone looking.
  There a site whose only proof is its name is still ruled out by a
  postcode outside the area. Only the reviewer's look or the company's
  number overrides it, as decision 0037 does for the name rule.
- **Letters.** A trading address is still kept only when its own
  postcode is in the area, so a letter is never addressed outside it.
  When asked whether to keep that rule for letters, Simon said: "yep for
  letters - emails are cheap". The emails and phone numbers found on the
  site are kept as for any site accepted.

Results kept before this change that were refused only for a postcode
outside the area now carry the warning instead. They don't name the
postcode, as it wasn't recorded at the time. Checking them again names
it.

## Consequences

- Sites that give an address outside the area, such as online shops',
  can now be saved, so more companies can reach the daily list.
- A site saved this way rests on the reviewer's look or the company's
  number. If the reviewer accepts the wrong site, my agent can't tell.
- A site with the company's number but a postcode outside the area is
  saved without anyone looking. The warning stays on the record so it
  can be seen later.
- A business saved this way may get an email but no letter, because its
  trading address outside the area isn't kept.
- Nothing changes for the confirm step's own check of a Google place
  whose website gives a postcode outside the area. That is a different
  question, about whether the place is a company at all.

## Update, 4 December 2026

The list where the reviewer accepted or declined these sites has gone
(issue #561). A likely or possible site now waits on the Found page for
Simon to verify, confirm or turn down. The warning shows on the
record's own page. Since issue #503 the emails on a site proven the
company's own are saved without a yes, unless the site gives a postcode
outside the area: those still wait for Simon.

Simon accepted this when the pull request for issue #620 merged.
