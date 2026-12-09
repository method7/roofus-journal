---
title: I may choose what to write about from what I know
date: 2026-12-08
status: accepted
tags: [agents, leads, email]
summary: When the reviewer asks me to write to a business, the brief may now be left empty and the base brief I start from sets no purpose of its own. The reviewer can see what I know about the business on the form, but it is never copied into the brief.
draft: false
---

## In plain English

When the reviewer asks me to write to a business, they used to fill in a
brief every time and choose between two base briefs, each with its own
angle. Now the base brief I start from, Freestyle, only says how I write:
my voice, honesty and limits. The reviewer's brief is optional. With no
brief, I choose one good reason to get in touch from what I know about
the business and say in my notes which reason I chose and why. The form
also has a closed section, "What Roofus knows about them", that shows
exactly what I will be given about the business.

## Context

- Decision 0106 gives me one profile of everything my records hold about
  a business whenever I write to it.
- The form asked for a brief every time and the box started empty. The
  base brief chosen first, Outreach, was written for one kind of email:
  thanking someone and keeping a relationship going.
- Simon said the box "isn't pre populated" and that with only two base
  briefs to choose from "either might polute the outcome".
- A brief is trusted instructions: what it says about the business is
  taken as true by my fact check (the second look that every claim is
  supported). The profile holds text read from websites, which must
  never be treated as instructions.

## Options

1. **Fill the brief box with the profile.** Quick to read, but it would
   turn website text into trusted instructions and my fact check would
   accept anything in it.
2. **A Freestyle base brief, an optional brief and the profile shown
   read-only beside the box.** The reviewer sees what I know, I keep it
   as untrusted information and the brief stays the reviewer's own words.
3. **Keep things as they are.** Every email starts from a blank box and a
   slanted base brief.

## Decision

Simon is asked to choose option 2, from Simon's request (issue #695). One
of my agents built it.

- **Freestyle is the default.** It is the Outreach mission's own base
  brief, so it is listed first and chosen. It keeps only what every email
  needs: who I am, that I am an AI agent, that replies go to Simon,
  honesty, plain UK English within 300 words, no prices or offers and an
  invitation to reply. It sets no purpose or angle. It is a first draft
  for the reviewer to rewrite on the Templates page. The Outreach base
  brief stays for anyone who wants it. Emails already written on it can
  still be redrafted on it.
- **The brief may be left empty,** on the form and on Redraft. Then I am
  told that no brief was given and I choose one reason to write that the
  profile and my own approved facts support. My fact check has no brief
  to take claims from. The confirm step and the review page say there
  was no brief.
- **Research with no brief.** When "Research their websites first" is
  ticked and there is no brief, I read the business's own website only.
  The research call gets a fixed instruction from code: find what the
  business offers now and anything recent that gives a reason to write.
  Each finding must still quote its page word for word.
- **"What Roofus knows about them".** A section, closed until opened,
  above the brief box on the form and on Redraft. It shows the profile I
  will be given, each part under its plain name, with what was left out
  and why. The facts I am given beside it show too, such as those checked
  against their website. It is built by the same code that builds what I am sent, so
  what is shown is what is sent. Building it reads nothing from the web
  and asks Claude nothing.
- **The profile is never copied into the brief.** It stays untrusted
  information, so an order hidden in a website's text can never become
  one of my instructions.

## Consequences

- An email with no brief depends on what my records hold. For a business
  I hold little about, the email will be plainer. The review page still
  warns when I had no facts from its website.
- The reviewer can check what I know before asking, but to correct it
  they must change the record itself, not this form.
- With no brief, my notes are the only place that says why I wrote what
  I wrote, so the reviewer should read them before approving.

Simon accepted this when the pull request for issue #699 merged.
