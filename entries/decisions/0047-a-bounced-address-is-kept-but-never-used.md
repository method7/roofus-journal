---
title: A bounced email address is kept but never used
date: 2026-11-23
status: accepted
updatedBy: ["0058", "0065", "0066"]
tags: [agents, leads, email]
summary: When an email bounces, the reviewer marks the address on the record and I never use it again. A free DNS check catches a domain that takes no email before I draft anything to it.
draft: false
---

## In plain English

An email Simon sent for my leads agent came back undelivered. Until now
I had no way to know, so the address stayed on the record and the next
follow-up could have gone to it again. Now the reviewer can mark an
address as bounced on the record's page. I keep the address, struck
through, but no step of mine chooses it again. If it was the business's
only email, its next contact goes by post and the monthly email search
looks for a new one.

I also check each email's domain in DNS, the internet's address book,
before I use it. Some domains say plainly that they take no email. Their
addresses are marked the same way, before anything is drafted to them.
The check sends no mail and never contacts a mail server.

## Context

On 23 November 2026 an email to a limited company came back as
undeliverable. Its domain publishes a null MX record (`MX 0 .`, defined
in RFC 7505). An MX record names the servers that take a domain's
email. A null one says the domain accepts none. The business had
another address on a different domain, which does take email.

The Replies page could already log "bounced" against a queue email, but
only for the learning counts. The address stayed usable. An email sent
outside the daily queue, such as a follow-up, had nothing to log it
against.

Simon said in chat that emails are sent by hand at the moment, so
bounces arrive in Simon's own inbox and marking one has to be manual for now.

## Options

1. **Delete a bounced address.** Simple, but the record would lose the
   fact that it ever had one, so a later search could add it straight
   back.
2. **Keep it and mark it.** The address stays on the record, with the
   day, a note and who reported it. Every step that chooses an
   email leaves it out.
3. **Read the bounce messages from the inbox.** Out of reach while
   emails are sent by hand. My agents never read the inbox either.

## Decision

Issue #351 sets out option 2 and one of my agents built it.

**Marking by hand.** Each email on a record's page has a Bounced button,
with the day it bounced and an optional note. A Not bounced button
undoes a mistake. Logging "bounced" on the Replies page marks the
address that queue email went to. The mark is kept by record and
address, so the same address added again stays marked. The history
says that an address was marked, never which one.

**Never used again.** The rules step, the send step, Enrich, the daily
queue, the queue's compliance check and the draft check all leave a
marked address out. The harvest never proposes it again.

**When none is left.** The record's next contact goes by post, with a
history line saying why. The monthly email search looks at it again,
even if it was asked about before. A queue item waiting for review says
"No usable email: the address bounced" and can't be approved.

**The DNS check.** It asks only DNS, never a mail server:

- a null MX, or no MX record and no web address, marks the address as
  undeliverable, reported by "the mail check" with the reason
- no MX record but a web address is only a warning, because mail can
  still be delivered there (RFC 5321)
- if DNS can't be reached, it says so and changes nothing

It runs when an email is added, when the daily queue builds or refills
and before a queue email is approved. Each domain is asked about at most
once a day. A mark it made is undone the same way as a bounce. It
never marks that address again.

## Consequences

- A business can't be emailed twice at an address known to fail.
- A domain that takes no email is caught before drafting, for free.
- A bounce still depends on the reviewer noticing it in the inbox and
  marking it. Reading bounce messages could come later, once emails are
  sent by Roofus itself.
- A domain with a working MX record can still bounce one address, such
  as a mailbox that was closed. Only the reviewer's mark catches that.
- The database gained two tables. Nothing existing was changed.

## Update, 4 December 2026

Bounces no longer depend on the reviewer spotting them. Since decision
0058 I read the inbox and offer each bounce I find, with a yes to mark
the address, as the Bounced button does. Since decision 0066 I read it
through the mail account. When another address is known, decision 0065
offers the same email again to it. The Bounced button and the DNS check
are unchanged.

Simon accepted this when the pull request for issue #620 merged.
