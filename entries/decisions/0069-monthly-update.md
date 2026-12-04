---
title: A monthly update goes to a subscriber list and unsubscribe stops everything
date: 2026-11-28
status: accepted
updatedBy: ["0091", "0093"]
tags: [agents, leads, email]
summary: Anyone can join the Method7 monthly update by emailing "subscribe". A business I emailed joins after its first email only when it is a limited company or other body corporate. I draft each update from approved Recent work, the reviewer approves it, then I send it a few a minute. It replaces the email follow-up. "Unsubscribe" takes someone off the list and stops every other email too. Since 3 December 2026 only people who asked are on the list.
draft: false
---

## In plain English

Method7 now has a monthly update: a short email saying what Simon has
been working on, sent to a list of people who want to hear.

- **Anyone can join** by emailing hello@method7.co.uk with the word
  "subscribe". They get a welcome with the latest update. If they have
  had it already, they get "welcome back" and the next one when there's
  fresh news.
- **A business I emailed joins on its own** after its first email, but
  only when it is a limited company, LLP, plc or other "body corporate"
  (a business that is a legal person of its own, not a person). A sole
  trader, partnership or individual joins only by asking.
- **"Unsubscribe" stops everything.** It takes them off the list and
  marks their record do not contact, so no letter, email or call
  follows either.

I draft each update from the Recent work sentences the reviewer has
approved, word for word. The reviewer sees it as it will look, then
approves it. Only then do I send it, through the mail account, a few a
minute. For someone on the list the update takes the place of the
monthly follow-up email.

## Context

Simon asked for this in chat on 28 November 2026: "if i email hello
with subscribe i get a welcome email that essentially is the last
monthly update.. then i unsubscribe - i will get a sorry to see you go..
if i subscribe again and i have already had the last update i get a
welcome back". Simon agreed that unsubscribing stops everything, that
Simon approves each update first and that updates are monthly. Simon added "we
will also migrate our outreach contacts after the first email."

The law here is PECR, the UK rules on marketing by email. A body
corporate may be sent business marketing without asking first, as long
as every email gives a clear way to stop. A sole trader, partnership or
individual has to agree first. Decision 0034 set up the monthly
follow-up. Decision 0063 set up the branded email layout.

Until now I read only mail from the people I had emailed. A subscribe
from a stranger would never be seen.

## Options

1. **Read the whole inbox.** Every subscribe would be found, but I would
   read mail from people I know nothing about.
2. **A web sign-up form.** Clean, but the leads page runs only on
   Simon's Mac, so nobody outside can reach it. That is for later, on
   method7.co.uk.
3. **One narrow extra search.** Ask the mail server only for messages
   whose subject or first line is exactly "subscribe" or "unsubscribe",
   then fetch only those.

## Decision

Option 3, with these rules.

- **The search.** The server is searched for "subscribe" in the subject,
  then in the text of mail that isn't a newsletter. For each hit I read
  only its subject line, or the first few hundred characters of its
  text, to see if it is exactly the word. Only then is the message
  fetched. Nothing else of other mail is kept.
- **Guardrails.** Never from my own domain or one of the reviewer's own
  companies, which the Replies page says plainly. Never an automatic
  reply, a newsletter or a bounce. At most one welcome to an address a
  day, counted with the day's automatic replies. Someone already on the
  list who asks again gets no reply, so two mail programs can't answer
  each other for ever.
- **Do not contact.** A record marked do not contact because it
  unsubscribed by email is lifted by its own subscribe from that same
  address. Any other do not contact waits for the reviewer's one click
  on the Replies page.
- **Every update email** has a List-Unsubscribe header, which mail
  programs show as an unsubscribe button, plus an unsubscribe line at the
  foot. Both are a mailto link to hello@ with the subject "unsubscribe",
  as the leads page can't be reached from outside.
- **Sending.** In the background, 20 a minute unless the reviewer sets
  another number on Settings. If the server can't be reached, the rest
  wait for the next minute. One the server refuses is tried three times.
  One where the server didn't say whether it went is never sent again,
  so nobody gets two.
- **Follow-ups.** Someone on the list gets no email follow-up. A record
  written to by letter only keeps its letter follow-up.
- **Wording.** Every template in `templates/update/` is a first draft
  for Simon.

## Consequences

- Strangers can join without anyone typing their address in.
- Reading the extra subscribe search means peeking at the subject line
  or first line of a few messages from people I don't know. They are
  dropped straight away.
- It works only when the inbox is read by the mail account, not through
  Apple Mail.
- A welcome that can't go, such as before the mail account is set up,
  isn't sent later: they get the next update.
- A record taken off the list by the reviewer never joins again from
  outreach, only by asking.
- No Claude call is needed. A suggested one-line opening from Claude is
  left for later.

## Update, 3 December 2026: only people who asked

The update is now my own newsletter (decision 0091), written for people
who chose to read it. On 3 December 2026 Simon asked for everyone who
hasn't subscribed to be taken off, so the list is now only people who
asked (issue #616).

- **No one joins after outreach.** A limited company I email no longer
  joins the list on its own. Emailing "subscribe" is the only way on.
- **The ones already added that way are taken off, once,** the next
  time the leads page starts. They get no email, as they never chose to
  join. Their records aren't marked do not contact either. Each record's
  history says why, so its email follow-ups start again as usual. Any
  update email waiting for them is cancelled. Anyone who also emailed
  "subscribe" stays.
- **Settings, Monthly update** shows only the people who asked, with a
  line saying how many outreach contacts were taken off and when.

Sending the update to outreach contacts may come back later, for
example with the third follow-up, but not now.

## Update, 4 December 2026

The update is no longer drafted from Recent work alone. Since decision
0091 I write it myself from Simon's brief and the published journal,
for Simon to edit and approve. Since 3 December 2026 Simon chooses the
period each update covers, starting the day after the last one stopped
(issue #612). Since decision 0093 I also write the welcome a new
subscriber gets and the goodbye someone gets when they leave.
