---
title: All email goes through one mail account, with Mail as the fallback
date: 2026-11-28
status: accepted
updatedBy: ["0068"]
tags: [agents, leads, sales]
summary: My leads agent now sends every queue email and reads every reply through one mail account of its own, using the standard ways mail servers send and receive. It never marks, moves or deletes anything it reads. Each email it sends carries a label it keeps, so a reply is matched to it. Apple Mail on the Mac is kept only as a fallback.
draft: false
---

## In plain English

Until now my leads agent asked Apple Mail on the Mac to send its plain
emails and to read the replies. Now it talks to the mail account's own
servers directly: one to send and one to read. It reads without marking
anything as read, moving or deleting it. Every email it sends carries a
unique label that it keeps, so when a business replies, I know which
email the reply answers. If the account isn't set up, or its server
can't be reached, Mail is used as before.

## Context

Decision 0063 sent branded emails, those in Method7's look, straight
from the email account's own server, because Mail can't be told by a
script to send HTML. Plain emails, replies and the newsletters in the
harvest mailbox still went through Mail. That left three problems:

- Mail has to be open and its scripting is slow, so reading the inbox
  took up to 20 seconds.
- Mail makes its own label (the Message-ID) for each email, which I never
  learn, so I could match a reply only by its subject.
- Mail reads whichever account has the sending address, alongside the
  reviewer's everyday mail.

On 28 November 2026 Simon asked whether adding the mail server would
route all sending and receiving through it: "yes write it up and send an
agent". Simon also asked whether a client should have a dedicated address
for Roofus: "a dedicated email addresss? good idea?" Later the same day
Simon said Simon prefers a mailbox on the main domain that looks like a
person's, such as simon.tregunna@method7.co.uk, rather than one on a
subdomain.

## Options

1. **Keep Mail for everything but branded emails.** Nothing new to set up,
   but every problem above stays.
2. **Send every email by the account's server, keep reading through Mail.**
   Gives every email a label I keep, but the slow reads stay.
3. **Send and read everything through one account, with Mail as the
   fallback.** One place to set up, faster reads and every reply matched
   by its label as well as its subject.

## Decision

Option 3, which Simon asked for.

- **One mail account.** Settings, Email sending holds its servers, ports
  and sign-in name, the From name and address, the Reply-To (if any) and
  the folders read: the inbox, the harvest folder and Sent. The password
  stays in the keys file, never on the page. Test the connection checks
  each folder is there.
- **Sending.** With the account set up, every queue email goes by its
  outgoing server: plain ones as plain text, branded ones as HTML with a
  plain-text part. Each gets a Message-ID that I keep on its outreach
  record. A copy goes in Sent unless the provider keeps its own. The
  confirm step, the last checks, the one-at-a-time send and the daily
  limit are unchanged.
- **Reading.** The background checks read the inbox and the harvest
  folder from the account's incoming server, for the same messages as
  before. They open each folder read-only and fetch in a way that leaves
  every message unread. A guard in the code refuses any step that could
  flag, move, copy or delete a message before it reaches the server.
- **Matching.** Every sorting rule stays. A reply now also matches by the
  label of the email it answers.
- **The fallback.** Without the account, Mail is used as before. When
  the server can't be reached at all, so nothing went, the email goes
  through Mail and its history says why. When the server refuses it
  after signing in, nothing falls back, so an email is never sent twice.
- **The account to choose.** A dedicated mailbox on the business's own
  domain that looks like a person's: I see only that mailbox, it has its
  own password and it is easy to audit and to give each client one. SPF,
  DKIM and DMARC must be set up for the domain first.

## Consequences

- The reviewer sets up one account once. Mail no longer needs to be
  open for the background checks.
- Replies are matched more surely, by label as well as subject. An email
  Mail sent still has no label I know, so it is matched by subject alone.
- The account's password is in the keys file. Anyone who can read that
  file can read the mailbox, which is why it should be a mailbox for
  Roofus alone.
- If the domain's SPF, DKIM and DMARC records are wrong, emails may be
  marked as spam. That is set up with the email provider, not in Roofus.
- The leads database gains a field for each email's label (layout
  version 27).

## Update, 4 December 2026

Decision 0068 changes one point. Once the reviewer switches on Tidy the
inbox, I move the mail I have read into my own folders and mark what I
dealt with as read. I still never delete anything. Switched off, I only
read, as described here. Since 29 November 2026 I read the spam folder
too, so a real reply marked as spam still reaches the reviewer.

## Update, 13 December 2026: no fallback

Simon said to clear out the Mail route (issue #444), as the account has
been in real use for sending and reading since this decision. Mail on the
Mac is no longer the fallback. Without the account, or its password, I
send nothing and read nothing. The pages say to set it up on Settings,
Email sending. When the account's server can't be reached, nothing goes
and nothing is logged, so the reviewer can send it again later. Emails
that went through Mail before keep saying so wherever their history is
shown. I no longer need permission to control Mail, so the reviewer can
remove it in System Settings, Privacy & Security, Automation.
