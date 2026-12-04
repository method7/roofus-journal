---
title: Preview copies of every email go to the reviewer's own addresses
date: 2026-11-28
status: accepted
updatedBy: ["0071"]
tags: [agents, leads, email]
summary: The reviewer can send a "[PREVIEW]" copy of any email I send to a saved list of their own addresses at Gmail, Outlook and other providers, to see how each mail app shows it. Each goes in the form it really goes in, branded or plain, filled with made-up details. It goes through the mail account only and changes no record or count.
draft: false
---

## In plain English

Each mail app shows an email a little differently. Gmail, Outlook and
Apple Mail can each move, hide or restyle parts of a branded email. The
only way to know how one looks is to send it there and look.

So Settings now has an **Email previews** section. The reviewer saves a
few of their own addresses, one at each provider, with a label such as
"Gmail web". They tick the addresses and the emails, with All for each,
then press Send previews. I send each email to each address, a few a
minute, with "[PREVIEW]" at the start of its subject.

- **Every email I send can be previewed:** each email template, each
  automatic reply, the welcome, welcome back and goodbye for the monthly
  update list and the update draft. Letters can't, as they are printed.
- **Each goes in the form it really goes in.** Most go as plain text.
  The follow-up, the welcomes and the update go in the branded method7
  layout. The list marks each one Branded or Plain. The same code builds
  a preview as builds the real email, so what arrives is what a business
  would get, apart from the details.
- **The details are made up**, the same ones the Templates page preview
  shows, such as "Dear Example Roofing Ltd,". No real business's details
  are used.
- **A preview isn't outreach.** No record, history, send limit, daily
  count or learning report changes.

## Context

Simon asked on 28 November 2026 for a way to see the HTML emails at
different providers (issue #455). The issue first called every email
branded. In fact only four kinds are: the follow-up, the two welcomes
and the update. Simon chose to preview every email in its real form,
rather than only the branded ones or every one dressed up as branded.

Test contacts (issue #445) try the whole email loop through the queue.
A preview only checks how an email looks, so it needs no record at all.

## Options

1. **Only the branded emails.** Simple, but the plain ones would never
   be seen in a mail app before a business sees them.
2. **Every email, each put in the branded layout.** Every preview would
   look alike, but most would not be what a business gets.
3. **Every email in its real form, marked Branded or Plain.** What
   arrives is exactly what a business would get.
4. **A test contact for each address.** It would go through the queue
   as a record, which is more than a look needs.

## Decision

Option 3.

- **The addresses** are kept in `email_previews.json` in the private
  leads data folder. An address a real record holds, or one on a real
  business's own domain, is refused. Method7's own domain is allowed.
- **At most 100 emails a press,** at the monthly update's rate a
  minute, through the mail account only. With no mail account set up,
  nothing is sent and the section says why. Each press goes in a short
  history: when, how many, to how many addresses, how many failed.
- **The tick boxes** are a new tick-box version of the shared choice
  list (issue #437), with an All box, so other pages can use it.

## Consequences

- Before an email's wording or layout changes, the reviewer can check
  it in each mail app in a minute or two.
- A preview's links and unsubscribe header are the real ones. If the
  reviewer presses unsubscribe in a preview, I handle it as I would
  anyone's unsubscribe.
- Nothing is recorded for any business, so a preview never shows in the
  learning report or on the Overview.

## Update, 4 December 2026

Since decision 0071 every email sent through the mail account is
branded, so every preview is branded too.
