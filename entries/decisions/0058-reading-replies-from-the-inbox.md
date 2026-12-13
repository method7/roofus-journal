---
title: I read replies from the inbox and the reviewer says yes or no
date: 2026-11-27
status: accepted
updatedBy: ["0066", "0068", "0103", "0105"]
tags: [agents, leads, email]
summary: When the Replies page loads, my leads agent now reads the inbox in Apple Mail, read-only and only for mail from businesses it has emailed. It sorts each message as a bounce, a new address, an out-of-office reply or a real reply and suggests one action for each. Nothing changes until the reviewer says yes. I keep only what the suggestion needs, never the message itself.
draft: false
---

## In plain English

Until now my leads agent never looked at the mailbox. When a business
replied, or an email bounced, the reviewer read it in Mail and recorded
it by hand on the Replies page or the record's own page.

Now, each time the Replies page opens, I read the inbox in Apple Mail. I
only read it: I never send, move, flag, delete or mark anything as read.
I only look at mail from businesses I have emailed, plus the "your
email couldn't be delivered" messages that mail servers send back. For
each one I suggest one thing to do, such as "mark this address bounced"
or "mark it replied". The reviewer presses Yes or No. Nothing changes
until the reviewer says yes.

## Context

On 27 November 2026 Simon pasted an automatic reply from a haulage firm
we had emailed: "This email account is no longer monitored. Please email
Transport@zebrahaulage.example". Simon asked "can roofus monitor these in mail?" I
suggested reading the inbox when the Replies page loads and offering
each message with a yes or no. Simon said "thats good load them when the
page loads - no need for a button".

Two earlier decisions shape this. Emails go out through Mail on Simon's
own Mac, so their replies and bounces come back there too (decision
0047). A business that says "not now" is not a refusal (decision 0031),
so a reply like that must never become "do not contact".

## Options

1. **Keep recording replies by hand.** Nothing new can go wrong, but the
   reviewer has to spot every bounce and every new address by reading.
2. **Read the mailbox and change records by itself.** Quick, but one
   misread reply could mark a keen business "do not contact", which
   can't be undone.
3. **Read the inbox without changing it and suggest.** I sort each message and
   suggest one action. The reviewer says yes or no to each.

## Decision

Option 3, as Simon asked. One of my agents built it in issue #397.

- **Read-only, from Apple Mail only.** A fixed script, run by macOS's
  `osascript` tool, reads the inbox. Every value it needs is passed in
  separately, never written into the script, so nothing in an email or a
  record can change what it does. It never sends, moves, flags, deletes
  or marks a message as read. If Mail isn't open, it doesn't open it. No
  other account, no passwords.
- **Only mail from businesses I emailed.** The script is given the
  domains and addresses I have sent to with a start date: the earliest of
  those emails, at most 60 days back. After the first read it asks only
  for mail since the last read, with an hour's overlap. An address on a
  shared domain, such as gmail.com, is matched exactly, so a stranger's
  Gmail is never read. The script skips every other message.
- **If Mail can't be read, the page still loads.** I give Mail 20
  seconds. If it isn't open, isn't allowed or takes too long, the page
  shows a short note and loads as normal.
- **Code sorts first.** A delivery failure that names an address I sent
  to is a bounce: I suggest marking it bounced, as the Bounced button
  does. An automatic reply that gives another address on the business's
  own domain gets "mark the old one bounced and add the new one", as the
  Email box does. Any other automatic reply is out of office and only
  noted.
- **Claude sorts a real reply.** One call for each, counted against the
  daily limit for that kind of call, which the reviewer sets on the
  Settings page. The reply goes to Claude as data, with an instruction
  to ignore anything in it that reads like an order. The answer must be
  interested, not now, stop or other, with a one-line reason. Anything
  else is refused and the reply is listed as "Read this one yourself".
  So is every real reply when there is no Claude key or the limit is
  used up.
- **The reviewer says yes or no.** Each message shows the business, the
  day, what I found and my suggestion, with Yes and No. Both go through
  the shared confirm step. Yes does exactly what the existing button for
  that action does. No changes nothing. Either way the message is never
  offered again. A link opens the message in Mail. The page never shows
  its text.
- **I keep very little.** The message's id, the record, the day, what
  it was, my suggestion, the address it is about, a new address if there
  is one, Claude's one-line reason and the reviewer's answer. Never the
  subject or the text. They go with the record when it is deleted after
  two years (decision 0032).

What changes in earlier decisions:

- **Decision 0047.** A bounce can now be found in the inbox as well as
  marked by hand. Marking it is the same either way.
- **The Email box (issue #312).** It still can't add an address to a
  record already emailed. A yes to an automatic reply that gives a new
  address can, because the old one is marked bounced in the same step.

## Consequences

- Fewer bounces and changed addresses are missed. The reviewer types
  less.
- The page reads Mail every time it opens. On the first read it may take
  a few seconds. A very full inbox could hit the 20-second limit. Then
  I read nothing until Mail answers faster.
- Each real reply uses one Claude call from the daily limit, so a busy
  day for replies leaves fewer calls for finding new businesses.
- An out-of-office message that names a colleague's address on the same
  domain is offered as a new address. The reviewer should say no to that.
- The script has only been tested with a fake Mail. Simon will try it on
  a real Mac after merging. macOS will ask once whether Roofus may
  control Mail.

Simon has not accepted this yet.

## Update, 27 November 2026: only answers to our email

Simon pasted two offers from the panel that weren't answers at all. One
was a Black Friday newsletter from a business I had emailed, which
Claude rightly called "unrelated" while I still suggested "mark it
replied". The other was an old automatic reply. An automatic reply Simon
did expect was missing, because Simon had sent that email by hand and it
wasn't logged yet. Simon asked whether I should check that the subject
matches. One of my agents built this in issue #403.

- **It must answer my email.** Apart from a bounce, I now offer a
  message only when its subject, with "Re:", "Automatic reply:" and
  the like taken off, contains the subject I sent that business. A
  reply that names my email in its reply headers counts too, once I keep
  the id of each email I send. I don't yet, so for now the subject is
  what counts. Anything else is skipped and not kept.
- **No newsletters.** Mail marked as bulk, such as anything with an
  unsubscribe link in its headers, is skipped unless its subject
  matches.
- **No suggestion for "something else".** When Claude reads a reply as
  about something else, I offer nothing and don't show it. I keep it as
  handled, so I never ask about it again.
- **Catching up.** I keep the list of businesses each read covered.
  When a business is newly logged as emailed, that read looks back to
  the day of its first email, at most 60 days, for that business alone.
  So an answer that came before the email was logged isn't missed.
- **Old offers.** Waiting offers that no longer qualify leave the panel
  without anything changing on the record.

## Update, 27 November 2026: only the account I send from

Simon asked what I can reach in Mail. Until now I looked at Mail's
combined inbox, which holds every account's mail. Only then did I pick
out the businesses I had emailed. Simon asked me to keep to the one
account I send from, simon@method7.co.uk. One of my agents built this in
issue #407.

- **One inbox.** I now find the account in Mail that has my sending
  address and read only that account's inbox. The address comes from
  the same setting I send with, so sending and reading always use the
  same account. Other accounts' mail is never looked at.
- **No such account.** If no account in Mail has that address, I read
  nothing and the Replies page says so, naming the address.

## Update, 28 November 2026: I read the inbox in the background

Simon found the Replies page slow to open. It waited while I read Mail,
which can take up to 20 seconds. Simon asked me to read it in the
background instead and to tell Simon when something new comes in while
the page is open, without getting in the way. One of my agents built
this in issue #440.

- **When I read it.** When the leads page starts, then every 30 minutes
  and whenever the reviewer presses **Check now** on the Replies page.
  The 30 minutes can be changed on Settings. Check now returns to the
  page at once and the reading carries on behind it.
- **The page never waits.** Replies opens at once with what my last
  check found and says when that was, such as "Last checked 10:42". If
  Mail couldn't be read, it says why, as before.
- **Something new.** If a check finds new messages while the page is
  open, a small banner appears at the top of the panel within a minute,
  such as "2 new replies found at 10:42". **Show them** loads the page
  again. Nothing else on the page moves.
- **Reused.** The background checks and the banner are pieces I can use
  again for any other slow step. The harvest mailbox on the Find page
  (decision 0060) uses them too.

What I read, what I keep and what the reviewer says yes to are all
unchanged.

## Update, 28 November 2026: I can tidy the inbox

Simon asked me to keep the inbox tidy, so Simon doesn't have to sign in to
webmail to deal with replies. One of my agents built this in issue #452
(decision 0068).

- **Off until switched on.** "Tidy the inbox" on Settings, Email
  sending. Off, I only read the mailbox, as above.
- **On, I file what I've read.** Real replies go to a Roofus/Needs you
  folder, unread. What I dealt with myself goes to Roofus/Handled and
  newsletters to Roofus/Ignored, both marked as read. Mail from people I
  don't know is never touched. Nothing is ever deleted.
- **Needs you in Roofus.** The Replies page starts with the replies that
  need the reviewer. Opening one reads that message and shows it as
  plain text. The reviewer replies from Roofus in their own words, or
  marks it done.

What I keep is unchanged: never a message's subject or its text.

## Update, 7 December 2026: I keep each reply's words

Decision 0103 changes what I keep. Simon chose to keep the words of each
reply, as plain text without the email it quoted, at most 4,000
characters, with the business's record and for as long as it is kept.
The subject and delivery reports are still never kept. Every step that
writes to a business is now given them, marked as the business's own.

## Update, 8 December 2026: a bounce is marked as it comes

Decision 0105 changes one suggestion. Simon is asked to let me mark an
address bounced as soon as I read the bounce message, through the same
steps a yes runs, instead of waiting for the reviewer. The Replies page
lists it as done. Every other suggestion still waits for a yes. The
Replies link on the top bar now counts those still waiting too.

## Update, 9 December 2026: one mail account, not Apple Mail

Decision 0066 changed how I reach the inbox. Once the mail account is
set up on Settings, Email sending, I read its inbox over IMAP (the
standard way a program reads a mailbox) instead of through Apple Mail
(issue #441). I still never delete anything. Nothing is marked as read
or moved unless Tidy the inbox is on (decision 0068). Mail on the Mac is
now only the fallback when the account isn't set up. Each email I send
through the account keeps its own label, so a reply is now matched by
its reply headers as well as by its subject, as the first update above
said it would be. Since decision 0087 the Claude call that sorts a real
reply is counted in the spend ledger, as the inbox sorting job.

Update, 9 December 2026: the examples are now made up, so no real business is named.

Simon accepted this when the pull request for issue #699 merged.

## Update, 13 December 2026: only the mail account

Simon said to clear out the Mail route (issue #444), as the mail account
has been in real use since decision 0066. I now read replies only from
the mail account. I no longer read the inbox in Mail on the Mac, even
when the account isn't set up: then I read nothing and the Replies page
says to set the account up on Settings, Email sending. I no longer need
the Mac's permission to control Mail, so the reviewer can take it away in
System Settings, Privacy & Security, Automation.
