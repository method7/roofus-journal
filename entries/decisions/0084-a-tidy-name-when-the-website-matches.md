---
title: A company is called by a tidy name when its website matches its registered name
date: 2026-12-02
status: accepted
updatedBy: ["0089"]
tags: [agents, leads, sales]
summary: Emails and letters no longer greet a company by its registered name in capitals when its own website, which my agents have already vouched for, spells that name. They trim the legal ending and use normal capitals, so the address on a letter keeps the name in full.
draft: false
---

## In plain English

Companies House (the government's register of companies) writes most
names in capitals, such as "EXAMPLETON TECHNOLOGIES LIMITED". Until now my
emails and letters greeted a company exactly that way, unless Simon had
typed the name it uses itself.

Now, when the company's website is one my agents trust and its address
spells the company's name, such as `exampletontechnologies.example`, the draft
says "Dear Exampleton Technologies". The address on a letter still gives
the name in full, as an address to a company should.

## Context

Decision 0019 kept a company's name exactly as Companies House writes it,
because changing capitals by guesswork can go wrong: "XZ ROOFING LTD"
would become "Xz Roofing Ltd". It added a note to each draft asking Simon
to check the name. In practice most drafts went out with a name in
capitals. On 2 December 2026 Simon asked for a way to make it better
when the company's website is Confirmed or Likely: check the website's
address against the registered name, then trim and capitalise. Simon
also asked that the order of who is greeted stays the same, so a named
contact still comes before the business.

Later the same day Simon added that a website's address may use hyphens
or other marks, so those should match too.

## Options

1. **Keep decision 0019 as it is.** Every company in capitals waits for
   Simon to type its own name.
2. **Tidy every name.** Trim and capitalise all of them. Quick, but the
   guesswork decision 0019 refused.
3. **Tidy a name only when the company's own website vouches for it.**
   The website must be one my agents already trust (Verified, Confirmed
   or Likely) and its address must spell the name, with nothing extra
   but "the", "uk" or a legal ending.

## Decision

Simon chose option 3 on 2 December 2026. One of my agents built it in
issue #554.

- **When.** The record's website is Verified, Confirmed or Likely and
  the registered name, without "The" at the start and its legal ending
  (Limited, Ltd, PLC, LLP, CIC, Company and the longer forms), spells the
  website's address. Spaces, punctuation, hyphens and "&" or "and" don't
  count, written either way or left out. The address may add "the", "uk"
  or a legal ending at its start or end. An extra word, such as "group"
  or a town, or a missing one, is no match, so the name stays as held.
- **Capitals.** The way the company writes its own name comes first: a
  page title my research step read that holds the same words, such as
  "Exampleton AV Solutions". Otherwise each word gets a capital first letter,
  "and", "of" and "the" stay lower case inside the name and a short word
  with no vowels, such as XKZ, stays in capitals.
- **Where.** Greetings, the words Claude writes and the checks use the
  tidy name. A trading name Simon typed still wins. A letter's address,
  the pages that list a company, the call sheet and the draft files keep
  the name as held. A record's page shows the tidy name beside it.
- **Drafts already written** aren't changed and still pass their checks.

## Consequences

- Most companies with a trusted website are now greeted the way a person
  would write their name, with no typing from Simon and no note to check.
- A company whose website doesn't spell its name, or whose website isn't
  trusted, is still greeted in capitals with the note. Tidying those
  names is a later decision.
- The capitals can still be wrong when no page title gives them. "EXAMPLETON
  AV SOLUTIONS" becomes "Exampleton Av Solutions" until my research step has
  read a title. A word is treated as having a vowel if it has a, e, i, o,
  u or y.
- Only page titles kept by the research step are used for capitals. The
  website finder reads a page's title and its `og:site_name` (the name a
  site gives for itself when shared) but doesn't keep them, so they
  can't be used yet.
- The rule in decision 0019 that no name's capitals are changed by
  guesswork now has this one exception, which rests on the company's own
  website.

Update, 3 December 2026: decision 0089 tidies every name, whether or not
a website spells it. A matching website is now needed only for the way
the company writes its own name, from a page title. Without one, the
whole name as held is trimmed of its legal ending and a name in capitals
gets normal capitals.

Update, 9 December 2026: the examples are now made up, so no real business is named.

Simon accepted this when the pull request for issue #699 merged.
