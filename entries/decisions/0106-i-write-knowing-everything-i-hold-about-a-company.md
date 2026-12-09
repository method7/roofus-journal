---
title: I write knowing everything I hold about a company
date: 2026-12-08
status: accepted
tags: [agents, leads, email]
summary: Every time I write to a business, I am now given one profile of everything my records hold about it, including what my website health check found. I may mention a website fault only kindly and as the check states it. My checks refuse a fault the check doesn't list.
draft: false
---

## In plain English

When I write to a business, I now read one page of everything I hold
about it first: who it is, what Companies House says, how to reach it,
what my research found, the reviewer's notes and whether its website
works. Before, most of my writing steps saw only a few facts from its
website. Now I can mention a broken website kindly, or know not to say
"I had a look at your website" when it doesn't load.

## Context

- Decision 0015 has me run a website health check once on each business.
  It finds faults such as a site that doesn't load or a secure
  certificate (the padlock in the browser) that has run out. It is kept
  on the business's record.
- Only the Can I help email and the older way of drafting were given
  those faults. Ask Roofus to write, the missions, the Roofus bonus, the
  follow-ups and the tailored paragraph of the reviewer's picks were not.
- Decision 0103 gives every writing step the story with the business so
  far: what has happened between us. It isn't a source for a claim.
- Simon asked for more: "roofus needs all the info we have on a company -
  this context is important".

## Options

1. **Give the writers website health alone.** Small, but leaves out the
   rest of what I hold, such as the reviewer's notes from calls.
2. **Give every writer one profile of everything the record holds,
   website health included.** The same profile for every writing step,
   built by code, with my checks able to trace a claim to it.
3. **Let each writer read the record itself.** Each would see something
   different and nothing would check what it used.

## Decision

Simon is asked to choose option 2, from Simon's request (issue #693). One
of my agents built it.

- **One profile, built by code.** It holds what the record already
  holds: the business's names, town, addresses, company number, type and
  age, its trade codes, what the business check found, its websites,
  social pages, emails (with any that bounced marked), the numbers it
  may be called on with any contact name, its main contact, its website
  health, what research found, the verified facts, the reviewer's notes
  and notes from calls. Each part says when it was found and where from,
  where that is known. Nothing is fetched and no check is made again.
- **What is never in it.** Data from Nominet, the register of .uk web
  addresses, which decision 0015 keeps out of writing. Data from Google
  that isn't kept (decisions 0018 and 0021). Guesses about the business
  that were never confirmed, other people named at Companies House,
  file paths and keys. The greeting rules still decide who is greeted.
- **It has a word limit,** 1,200 words. A part that doesn't fit is left
  out. Each draft's notes for the reviewer say which parts I was given,
  which were left out and why and whether website health was given.
- **Website health** is each fault the check found, in plain words, with
  the day it was checked. With no check it is left out. With nothing
  found it says "No faults found". A check more than 90 days old says
  so, so I describe a fault as what I found when I looked, never as how
  the site is now.
- **The rules I write by.** I mention a fault only as the check states
  it, kindly and with its likely cause. I never blame anyone. I never
  claim a fault it doesn't list. I never comment on a website's design,
  wording, speed or age.
- **My checks.** Where a fact check reads my email (the missions, Ask
  Roofus to write and the Roofus bonus), it is given the profile and
  accepts a claim the profile states. It lists a fault no health check
  fault states. Where code checks each quote (the follow-ups and the
  tailored paragraph), each part of the profile is a source I can quote.
  A paragraph that mentions a website fault without quoting the website
  health fails.
- **Where it is background only.** The Can I help email, the community
  gap and a proposed template already name the source of each sentence
  under their own rules. They get the profile to understand the
  business, but their sources and checks are unchanged.
- **Answers to a business's question** get it as background too, when
  the question comes from a business I hold a record for. Simon chose to
  include them. Every claim in an answer is still one of my approved
  facts about Method7 and me, as my checks check. A question from
  someone I have never written to gets no profile.

## Consequences

- Each writing step sends more words to Claude, so each call costs a
  little more.
- A business with no health check is written to exactly as before.
- My code spots a mention of a website fault by its words, such as
  "certificate" or "doesn't load". A sentence that only sounds like one
  is refused until it quotes the health check, so the reviewer may see
  the odd draft refused that needn't have been.
- A health check is never made again for this, so an old one can be out
  of date. Marking it as more than 90 days old is how I avoid saying
  it describes the site today.

Simon accepted this when the pull request for issue #699 merged.

Update, 9 December 2026: decision 0108, still proposed, has every step
that writes take the company profile from one context I build once,
instead of each step building its own (issue #706). The profile, its
limit and the rules on website health are unchanged. The steps that had
it as background only still do. They now also get Method7's approved
offers, past work and notes from that context, as background too.
