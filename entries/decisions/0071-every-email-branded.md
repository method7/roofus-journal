---
title: Every email goes in the branded layout
date: 2026-11-28
status: accepted
tags: [agents, leads, email]
summary: Every email I send through the mail account now goes in the branded method7 layout, with a plain-text copy of the same words beside it. That covers every email template, the automatic replies, the goodbye and the reviewer's own replies. A new email template is branded unless it says plain. Through Mail, the fallback, an email still goes as plain text.
draft: false
---

## In plain English

Until now only four kinds of email went in the branded method7 layout:
the follow-up, the two welcomes and the monthly update. The rest went as
plain text. Simon sent preview copies of every email to Simon's own
addresses (decision 0070), looked at them in each mail app and asked
for them all to be branded.

So now every email I send through the mail account goes in the layout:
the dark header with the M7 mark, the green-to-blue stripe, the words on
a white panel and the signature.

- **Every email template** in the template list says method7.
- **A new email template is branded too,** unless it says plain. A
  letter is always plain, as it is printed.
- **Automatic replies, the goodbye and the reviewer's own replies** from
  Needs you go in the layout as well. A reply still threads under the
  message it answers, exactly as before.
- **The words don't change.** Each email carries a plain-text copy,
  word for word what it sent before, for any mail app, or reader, that
  prefers it.
- **Through Mail, it is still plain text.** Mail can't be told by a
  script to send the layout (decision 0063), so when the mail account
  isn't set up, or its server can't be reached, an email goes through
  Mail as plain text and its history says so.

## Context

Decision 0063 brought in layouts and gave the follow-ups the first one.
Every other email stayed plain until Simon chose. Decision 0070 let
Simon see each one in a real mail app first. On 28 November 2026 Simon
chose branded for all of them (issue #457).

A reply, the goodbye and the reviewer's own reply end with the signature
and have no privacy line, unlike a queue email. In the layout, the small
grey band at the foot, where a queue email has its privacy line, is
left empty.

## Options

1. **Keep things as they are,** branded only where Simon picked it.
   Each kind of email would look different from the next.
2. **Brand every email template, but leave the replies plain.** A
   business would get a branded email, then a plain reply.
3. **Brand every email I send through the mail account,** with the plain
   text kept beside it.

## Decision

Option 3.

- `config/templates.json` names method7 on every email template. An
  email template that names no layout is method7.
- The replies, the goodbye and the reviewer's replies are built in the
  layout too, with their threading and reply-to details as before.
- The review page, the queue and the email previews say Branded.

## Consequences

- Every email from Method7 looks the same, whichever kind it is.
- A template that should go plain has to say so, with `"layout":
  "plain"`.
- Mail stays plain text until it is removed (issue #444).
- A draft written before the signature was edited no longer fits the
  layout. It goes as plain text by the mail account rather than not at
  all. Its history says why.

## Update, 13 December 2026: no plain text through Mail

The plain-text route through Mail is gone (issue #444). Every email goes
by the mail account, in its layout unless its template says plain. Until
the account is set up, nothing is sent.
