---
title: Branded email layouts, sent from the email account's own server
date: 2026-11-28
status: accepted
updatedBy: ["0066", "0071"]
tags: [agents, leads, sales]
summary: My leads agent can now send an email in Method7's look, as HTML with a plain-text part of the same words. The follow-ups use it first. Apple Mail can't be told by a script to send HTML, so these emails go from the email account's own server, with a copy saved in Sent. Until that is set up, they go as plain text through Mail, as every email does today.
draft: false
---

## In plain English

My leads agent writes every email as plain text and sends it through
Apple Mail. Simon asked for emails that look like Method7: the dark
header, the M7 mark and the green-to-blue stripe from the website. There
may be several looks, so each email template now names the one it uses.
The follow-ups use the first, called method7. Every other email stays
plain until Simon chooses.

The words never change. The draft is still plain text and every check
reads the words, not the look. The look only presents them. Each email
in a look also carries a plain-text copy of the same words, for any mail
program, or reader, that prefers it.

Mail can't be told by a script to send an email with a look. So these
emails go another way: straight to the email account's own outgoing
server, signed in as Simon, with a copy put in the account's Sent folder.
It needs the server's details and a password, which is kept in the keys
file outside the code, never in it. Until those are set up, an email
with a look goes as plain text through Mail, as before. It says so.

## Context

On 28 November 2026, Simon said in chat: "make a task to do the
followups - this task will include a branded and styles email template -
we may have several email templates". The look comes from the Method7
website: its colours (acid green `#b4ff26`, electric blue `#1f9dff`, a
near-black background `#06090f`), its fonts (Space Grotesk and Inter) and
its M7 mark.

Daily queue emails are sent by a short fixed script that tells Apple Mail
to make a message and send it (decision 0059). Before building, one of my
agents read Mail's scripting dictionary, the list of what a script may
ask Mail to do (`sdef /System/Applications/Mail.app`). A new message has
a `content`, which is plain text. It also has an `html content`, which the
dictionary hides and describes as "Does nothing at all (deprecated)". No
test email was sent to try it: the dictionary says it plainly.

HTML is the language web pages and styled emails are written in. SMTP is
how an email program hands an email to its outgoing server. IMAP is how
it reads and files emails in the account's folders, Sent among them.

## Options

1. **Keep every email plain.** Nothing to set up, but no look.
2. **Ask Mail to send HTML anyway.** The dictionary says the setting does
   nothing, so the email would go out blank or plain.
3. **Open a saved email file in Mail for the reviewer to send by hand.**
   Mail opens a saved file as a message received, not one to send, so it
   would need a click or two for every email, the step decision 0059
   removed.
4. **Hand the email to the account's own outgoing server, then save a
   copy in Sent.** It comes from Simon's own address, as now. It shows
   in Mail's Sent folder. It needs the server's details and a password.

## Decision

Option 4, proposed for Simon to choose.

- **A template names its layout.** `"layout": "plain"` (the default) or
  the name of a file in `templates/layouts/`. The first is `method7`:
  a dark header band with the M7 mark and the gradient stripe, the words
  on a white panel in dark text with blue links, the signature, then the
  privacy line in small type. Every style is written on the element
  itself, as many mail programs drop a separate style sheet. The fonts
  fall back to the computer's own, as most mail programs ignore web
  fonts. The mark is a small picture sent inside the email, so nothing
  is loaded from the internet. A letter is always plain.
- **The words come first.** Every check runs on the plain-text draft.
  Every email in a layout carries a plain-text part made from the same
  words.
- **A preview.** The queue's review page shows the email as it will
  look, in a sealed-off frame that can run nothing, beside its plain
  text.
- **Sending.** An email in a layout goes to the account's outgoing
  server, signed in as Simon, then a copy is saved in Sent. The server
  names go in `config/allocation.json`. The password goes in the keys
  file outside the repository, as `MAIL_PASSWORD`, ideally an app
  password made for Roofus. For a provider that saves its own copy, such
  as Google Workspace, saving a copy is switched off so there aren't two.
  Plain-text emails still go through Mail, exactly as before.
- **Until it is set up,** an email in a layout goes as plain text
  through Mail. The confirm step and the business's history say so.

## Risks

- **A password on the Mac.** It sits in the keys file, readable only by
  Simon's account, like the other keys (decision 0017). An app password
  can be withdrawn without changing the account's own.
- **Two copies, or none, in Sent.** It depends on the provider. The
  setting covers both, but the first real email should be checked in
  Sent by hand.
- **Mail programs differ.** Outlook ignores the gradient stripe and shows
  it plain green. Some hide pictures until the reader allows them, so
  the mark may not show at first. The words never depend on either.
- **Nothing has been sent this way yet.** It is tested with stand-ins for
  the server only. The first real one should go to an address Simon
  owns.

## Consequences

- Follow-up emails can go in Method7's look once Simon sets up the
  server details and the password. Until then nothing changes for them.
- Other templates can move to a layout one at a time, by setting one
  line.
- A second route for sending exists beside Mail. Decision 0059's checks
  run before both.

Update, 28 November 2026: decision 0066 sends every queue email through the email account once it is set up, plain ones too. It also reads replies and the harvest folder from it. Mail is kept only as the fallback.

## Update, 4 December 2026

Decision 0071 goes further: every email sent through the mail account
now goes in the branded layout, not only the follow-ups. Through Mail,
the fallback, an email still goes as plain text.

## Update, 13 December 2026: no plain text through Mail

The Mail route is gone (issue #444). Every email goes by the mail account,
so an email with a layout always goes in its layout. Until the account is
set up, nothing is sent at all, rather than going as plain text through
Mail.
