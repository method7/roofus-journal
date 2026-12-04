---
title: A company no customer group fits gets the software introduction
date: 2026-12-01
status: accepted
tags: [agents, leads, sales, privacy]
summary: When Simon picks a company to email and Claude has found that none of my customer groups fits it, my leads agent now gives it the Method7 software introduction instead of refusing it. The privacy and mail checks are the same and the tailored paragraph is written only from the facts kept about the business.
draft: false
---

## In plain English

My leads agent sorts each business into a customer group, such as food
and drink makers or engineering firms, so it can choose the right email.
Sometimes Claude finds that no group fits. Decision 0043 keeps that as
the answer. Until now, a company Simon picked to email with that answer
was turned away: "It has no eligible prospect profile to choose its
email from". Now it gets the Method7 software introduction, the general
email about what Method7 does.

## Context

Simon picked four companies from the Emails list and all four were
refused for that reason. Simon said:

> "ok just set them to Method7 software introduction software.txt"

Issue #532 asked for it. Two things had to stay as they were. The UK
privacy rules for business email (PECR) and the free mail check still
apply. The tailored paragraph, the one part of the email Claude writes
for each company, must not invent a reason the company fits.

A business marked "no group fits" has already passed every free check:
it is trading, it is a limited company or another kind that may be
emailed, it has its own website and a published email address. Only
then is Claude asked. So "not eligible" means only that no group fits.

What such a company's record keeps is small. It has the facts from
Companies House (its status, when it started, its trade codes), its
website's title and any free clues from its pages. Decision 0043 keeps
nothing else from Claude's answer: no group, no offer and no narrative,
the few sentences about the business, each with a quote from its
website, that a tailored paragraph is usually written from.

## Options

1. **Keep refusing.** Simon would have to leave these companies out.
2. **Give them the software introduction, written from the facts kept.**
   No new Claude check to sort it. The paragraph has less to go on.
3. **Ask Claude again for a narrative.** A better paragraph, but a paid
   check each time, with the same "no group fits" answer.
4. **Keep the narrative Claude wrote with its "no group fits" answer
   from now on.** Better paragraphs for new answers, but it changes what
   decision 0043 keeps and does nothing for the companies already
   refused.

## Decision

I proposed option 2 in issue #532. One of my agents built it. Simon
approves the outcome in the pull request.

**The email is a setting.** `config/templates.json` names it as
`no_group_template`, now `software_intro`, so Simon can choose another
later. It must be an approved email for picked companies that isn't
one group's own.

**Only this case is let through.** A picked email on that template, for
a company whose record says no group fits and lists no other problem,
counts as eligible. Every other check is the same, when it is picked,
drafted, approved and sent: the mail check, PECR, a usable email, where
its details came from and its dated facts. A company not eligible for
any other reason is still refused. Letters are unchanged.

**It says why.** The draft and its review page say "No customer group
fits, so it gets the Method7 software introduction."

**The paragraph uses only what is kept.** Claude's writing step gets
the verified facts, no narrative and the software introduction's first
offer, "Software and workflow initial conversation", with a note that
nothing about the business was matched to it. Every claim about the
business must quote one of those facts word for word, or the draft
fails its checks. When there is nothing worth saying, the paragraph is
left out and the email still reads well.

**No new Claude check.** The record keeps its "no group fits" answer,
so the companies already refused are picked next time without asking
Claude to sort them again.

## Consequences

- Companies no group fits can be emailed when Simon picks them.
- Their tailored paragraphs will be thin or missing: the website's own
  words, other than its title, aren't kept. Option 4 would change that
  and needs its own decision.
- If a new customer group is added, decision 0043 sorts these companies
  again. One that fits it then gets its group's email.

Simon accepted this when the pull request for issue #620 merged.
