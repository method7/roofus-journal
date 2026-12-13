---
title: I find companies in the newsletters in a harvest mailbox
date: 2026-11-27
status: accepted
updatedBy: ["0066"]
tags: [agents, leads, email]
summary: The reviewer drags newsletters from limited companies into a mailbox in Apple Mail called Roofus-harvest. When the Find page loads, my leads agent reads that mailbox, read-only, finds each company's name, website, email, company number and postal address, checks it with Companies House where it can and offers it to add as a new record or to an existing one. Nothing is added until the reviewer says so and a missing company number never blocks it.
draft: false
---

## In plain English

Most of my new businesses come from Google Maps or the Companies House
file. Both give a name, but finding a working email takes more digging.

A newsletter already has one. So the reviewer now signs up to
newsletters from local limited companies and drags them into one mailbox
in Apple Mail, called Roofus-harvest. Each time the Find page opens, I
read that mailbox and no other. I never send, move, delete or
mark anything. For each company I find its name, its website, the best
address to write to, its company number if the newsletter gives one and
its postal address. Then I offer it with three buttons: add it as a new
record, add its email to a record I already have or skip it. Nothing is
added until the reviewer presses one.

## Context

On 27 November 2026, once I could read the inbox (decision 0058), Simon
asked: "can i ask claude to monitor a directory or folder for emails i
put in there". Simon had started signing up to newsletters from limited
companies that use contact forms. On matching them to Companies House Simon
said: "my bet is most emails wont have a CH number... if the go great it
can be verified but it shouldnt be a blocker". Simon made the mailbox and
named it Roofus-harvest.

Until now a record's name and town could only come from Companies House
or the business's own website, never from Google (decision 0018). A
newsletter is neither, so this is a new kind of source.

Email may only go to a body corporate, such as a limited company, LLP or
plc. A limited company needs no consent for a business email, but the
email must say where its details came from and offer a way to opt out.

## Options

1. **Keep finding emails only on websites.** Nothing new to check, but
   the reviewer's newsletters go unused.
2. **Add every company found straight away.** Quick, but one misread
   footer makes a wrong record. Some newsletters come from sole
   traders, who can't be emailed without consent.
3. **Read the mailbox, find what I can and let the reviewer choose.**
   Code does the finding, Companies House checks it where it can and the
   reviewer adds or skips each company.

## Decision

Option 3. One of my agents built it in issue #406.

- **One account, one mailbox, read-only.** A fixed script, run by
  macOS's `osascript` tool, as for the inbox, finds the account in Mail
  whose addresses include the one I send from, simon@method7.co.uk. It
  reads only that account's mailbox named Roofus-harvest, for the last
  90 days. It never looks in another account or On My Mac. The address,
  the name and the time span go in separately, never written into the
  script. Another name can be set in the settings file. If no account has
  the address, or it has no such mailbox, the page says which and how to
  make it. A newsletter read once is never read again.
- **Code finds first.** The website is the sender's own domain, unless
  the newsletter came through a mailing service such as Mailchimp or
  from a free address such as Gmail. Then it is the domain the links go
  to most, leaving out social media and tracking links. I choose a
  general address on that domain, such as `info@` or `hello@`. I leave
  out no-reply ones. An address that looks like a person's, such as
  `jane.smith@`, is marked so and never chosen for the reviewer. The
  reviewer may pick it.
- **Claude only fills a gap.** When code can't find the name, website or
  company number, I may ask Claude once, counted against the daily limit.
  The newsletter goes as data, with an instruction to ignore anything in
  it that reads like an order. I keep a value only if it appears word
  for word in the newsletter.
- **Companies House helps but never blocks.** With a company number I
  look it up. Without one I search by name and offer the best match for
  the reviewer to accept. With no match, or no key, I offer what the
  newsletter gave.
- **The reviewer chooses.** Each company is one row, with what I found,
  any record it may be already and the buttons. Each goes through the
  shared confirm step. A new record says it came from "a newsletter in
  the harvest mailbox", with the day. Its email is kept as one the
  reviewer found, as the Email box keeps one.
- **Ready for the queue without typing.** Each row has a letter group,
  offered from the company's trade codes when Companies House gives them,
  otherwise Software. Adding keeps it. It also saves the newsletter's domain
  as the record's website when it has none, as a website the reviewer
  accepted. The Prepare button then gives the record its action. Then
  enrich reads its website as for any other record.
- **Sending stays legal.** A record that Companies House confirms as a
  limited company, LLP or plc is emailed like any other. One without
  that shows "Company type not confirmed" and isn't emailed. If its name
  ends Ltd, Limited, LLP or plc, the reviewer can press "It's a limited
  company" on its record page, which keeps the reviewer's answer and the
  day. Simon said a missing Companies House match "shouldnt be a
  blocker", so from then on the reviewer's word stands in for the
  Companies House check in my rules step and in enrich's checks. The
  record gets its email action and can join the queue like any other.
  Its page, its history and its action all say "Company type confirmed
  by the reviewer, not by Companies House." If Companies House ever does
  check it, that check comes first.
- **I keep very little.** The message's id, the day, what I found, the
  Companies House match and the reviewer's answer. Never the subject or
  the text of the newsletter. They go with the record when it is
  deleted after two years (decision 0032).

What changes in earlier decisions:

- **Decision 0018.** A record's name and company number may now come
  from a newsletter the business sent, with its own kind of source. It
  has no web page, so it is never mistaken for the business's website.
- **Decision 0058.** The same way of reading Mail now reads one more
  mailbox (the harvest mailbox) and nothing else.

## Consequences

- The reviewer gets companies with a working email from a few minutes
  of signing up and dragging.
- "It's a limited company" now lets a record be emailed with no
  Companies House check at all, so a wrong press means an email to a
  business that may not be a company. The reviewer should press it only
  when the name, or the newsletter's footer, says Ltd, Limited, LLP or
  plc.
- The website saved from a newsletter rests on the reviewer's yes, with
  no page read to prove it, so it never counts as proven for a letter
  about a website fault.
- An email kept from a newsletter is chosen for the privacy line by its
  domain, as one typed in the Email box is. On the website's own domain
  the line says the details came from "your website", though they were
  read in the newsletter. Simon may want wording that names the
  newsletter.
- The footer's postal address is kept with what I found, but not put on
  the record, so no letter goes to an address that isn't proven.
- The script has only been tested with a fake Mail. Simon will try it on
  a real Mac after merging.

## Update, 28 November 2026: I read the mailbox in the background

The Find page used to wait while I read the harvest mailbox. Now I read
it in the background, as I do the inbox (decision 0058, issue #440):
when the leads page starts, every 30 minutes after and whenever the
reviewer presses **Check now** on the Find page. The page opens at once
with what my last check found and says when that was. If a check finds
new companies while the page is open, a small banner offers to show
them. What I read and find is unchanged. So is what the reviewer
chooses.

## Update, 4 December 2026

Once the mail account is set up (decision 0066), I read the harvest
folder through it instead of through Apple Mail, read-only as before,
with the same messages from the same days. Mail is the fallback.

Simon accepted this when the pull request for issue #620 merged.

## Update, 13 December 2026: no fallback

Mail is no longer the fallback (issue #444). I read the harvest folder
only through the mail account. Until it is set up, I read nothing and the
Find page says to set it up on Settings, Email sending.
