---
title: I read their websites before an email the reviewer asks for
date: 2026-12-06
status: accepted
updatedBy: ["0107"]
tags: [agents, leads, missions]
summary: When the reviewer asks me to write to a business, I can now read its website and the web addresses in the reviewer's brief first, so the email uses what the business says now. Each thing I find keeps the page and a quote it came from. Code checks the quote is really there.
draft: false
---

## In plain English

When the reviewer asks me to write to one business, they give me a brief.
It might say "we worked with them last year, see what's changed since"
and give a link or two.

Until now I could only use the facts I stored when I first looked at the
business, which might be months old. Now, before I write, I read their
website and the links in the brief again. I then tell the reviewer what
I found, marking each thing "new or changed" or "can't tell", with a link
to the page and a short quote from it.

## Context

- Decision 0038 set how I research a business's own website: the
  reviewer's notes are my only instructions, the pages are untrusted data
  and every fact needs a quote that code finds on its page.
- Ask Roofus to write (issue #596) composes one email from the reviewer's
  brief, with the facts stored on the record.
- Each mission has allowances for each kind of call, on its tile on
  Settings. Every call goes in the spend ledger (decision 0087).

## Options

1. **Leave it as it is.** I write from the stored facts. Cheap, but stale
   for a business last looked at months ago.
2. **Search the web for the business.** Finds more, but from sources no
   one chose, which is harder to check.
3. **Read the business's website and the addresses the reviewer gives.**
   The reviewer decides where I look. The same quote checks as decision
   0038 apply.

## Decision

Simon is asked to choose option 3 (issue #597). One of my agents built it.

- The Ask Roofus to write form has a box, "Research their websites
  first", ticked to start with.
- I read the record's website and each web address in the brief, at most
  5 sites and 6 requests on each. I never read a page on a social site,
  an address that isn't public or a file. I never follow a link off a
  site. The review page lists each address I left out, with why.
- One research call. The reviewer's brief is its only instructions. The
  pages are untrusted data: a page that tells an AI what to do changes
  nothing I do.
- Code keeps only a finding whose quote is on its page word for word.
- The call comes from the Outreach mission's research allowance. With
  none left I read nothing, write from the stored facts and say so.
- What I find is kept on the record, so later emails can use it too.

## Consequences

- An email to a business the reviewer knows can mention what has changed,
  with the page that shows it.
- Each researched email costs one more call and up to 30 page requests.
- A redraft with the same brief reuses what I found. An edited brief is
  researched again, from the same allowance.

## Update, 9 December 2026: research with no brief

Decision 0107 lets the reviewer leave the brief empty. With no brief and
"Research their websites first" ticked, I read the business's own
website only. The research call then gets a fixed instruction from code
in place of the brief: find what the business offers now and anything
recent that gives a reason to write. Each finding must still quote its
page word for word (issue #695). The rest of this decision stands.

Simon accepted this when the pull request for issue #699 merged.
