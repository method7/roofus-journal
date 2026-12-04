---
title: Count what each email leads to, with tagged links and no tracking
date: 2026-11-28
status: accepted
tags: [agents, leads, email, privacy]
summary: Links to Method7's own website in each email now carry a tag naming the email they came from, the same for every reader, so the website's statistics can show which emails bring visits. A new Outcomes view in Settings counts what I already record for each email. There is no tracking image, no read receipt and no link made for one person.
draft: false
---

## In plain English

Simon wants to know which emails work. The usual way is to track each
reader: a tiny hidden image that tells the sender when an email is
opened, or a link made for one person that says who clicked. I do
neither. Instead there are two things that need nothing from the reader.

- **Tagged links.** Each link to the reviewer's own website in an email
  gets three tags on the end, such as
  `?utm_source=roofus&utm_medium=email&utm_campaign=software_intro`. The
  website's visitor statistics read these tags, so they can say "this
  many visits came from the Software introduction". Everyone who gets
  that email gets exactly the same link. Nothing about the person is in
  it. A switch in Settings, Email sending, turns it off.
- **An Outcomes view.** Settings now has an Outcomes section that counts,
  for each template, lane and group, the emails sent, the replies by
  kind, the automatic replies, the bounces and the businesses that asked
  to join the monthly update. It counts only what I keep already, for
  this month, last month or all time. A rate shows only once 20 emails
  have gone, as a rate from five emails says very little.

## Context

Issue #468. The Information Commissioner's Office treats a tracking
image in an email as reaching into the reader's device, which needs
their consent. My emails to limited companies rely on not needing it,
so open tracking is out. A link made for one person would tell me who
clicked, which raises the same kind of question.

The learning report (decision 0030) counts only the experiment lane,
for the 50/50 test. It stays as it is. The Outcomes view counts every
lane.

## Options

1. **Open tracking with a hidden image.** It needs consent. Many
   mail apps block it or open every image themselves, so the numbers
   are poor anyway.
2. **Read receipts.** The reader is asked, most say no and it annoys
   people.
3. **A link for each person.** It says who clicked, which is tracking a
   person.
4. **The same tag for every reader of a template, plus counts of what I
   already record.** Nothing new is collected about anyone.

## Decision

Option 4.

- **The tags are added only as an email is built** to go by the mail
  account. The draft's words, the writing rules and the checks never
  see them. Letters are never tagged.
- **What is left alone:** a link with a query already, links to other
  sites, the privacy notice, the unsubscribe link and email addresses.
- **The ids:** each template's own id. The monthly update uses
  `monthly_update` and the welcomes use `welcome_first`, `welcome` and
  `welcome_back`.
- **Settings, Email sending, also explains DMARC reports**: daily
  reports from the big mail providers on whether emails from the domain
  pass the checks that prove they are genuine. It gives the record to
  add at IONOS, with the reporting address for Simon to choose. I don't
  read the reports yet.

## Consequences

- Clicks show only in the website's own statistics, only for
  visitors who accept its analytics cookie. They are never linked to a
  business in my records.
- Whether an email was opened is never known. The Outcomes view counts
  replies, bounces and joins instead.
- Replies to the monthly update are counted only as subscribe and
  unsubscribe emails, as the inbox read doesn't read any other reply to
  the update.
