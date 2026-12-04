---
title: I tidy the inbox into my own folders and real replies wait in Roofus as Needs you
date: 2026-11-28
status: accepted
tags: [agents, leads, email]
summary: Once the reviewer switches it on, I file the mail I have read into four folders of my own, marking what I dealt with as read and never deleting anything. Real replies go to a Needs you folder and show in Roofus as a list, where the reviewer reads each one, replies from the mail account or marks it done, without going to webmail.
draft: false
---

## In plain English

Until now I only ever read the mailbox. Everything I read stayed in the
inbox, unread, so the reviewer still had to sign in to webmail to see
what had come in and to answer it.

Now I can keep the inbox tidy. After each check I put each message I
have read into one of my own folders:

- **Needs you:** real replies a person should answer. Left unread.
- **Handled:** what I dealt with myself, such as an unsubscribe, a
  bounce or an out-of-office reply. Marked as read.
- **Ignored:** newsletters and other mail that answers nothing I sent.
  Marked as read.
- **Done:** the ones the reviewer has dealt with.

I never delete anything and I never touch mail from people I don't
know. The tidying is off until the reviewer switches it on.

The Replies page now starts with **Needs you**, with a count that also
shows in the top bar and on the Overview. The reviewer opens one, reads
it, writes a reply in their own words and sends it from the mail
account, as a proper reply in the same thread. Or they mark it done, or
"not for Roofus".

## Context

On 28 November 2026 Simon asked whether I could clean up the inbox. Simon
said: "1. folders you choose names 2. move to folder but the app should
interface them... as needing attention - we shouldnt be going to the
mail.ionos all the time and logging in.."

Decision 0066 has me read the mail account by IMAP, the standard way
mail programs read a mailbox, through a strict list of allowed commands
that can't change anything. Moving mail means widening that list, so
the risk is that a mistake, or a message written to trick me, could get
mail deleted.

## Options

1. **Stay read-only.** Nothing can go wrong in the mailbox, but the
   reviewer keeps going to webmail.
2. **Move mail with a wide set of commands.** Simple, but the same
   commands that move mail can delete it.
3. **A second, narrow list for filing.** Exactly the few commands
   filing needs, each checked before it is sent, with deleting left out
   altogether.

## Decision

Option 3.

- **The allow-list.** Filing goes through its own connection. It may
  open the inbox or one of my folders to file from it, mark a message
  as read (and set no other flag), move or copy a message into one of my
  folders, list my folders and make them. Nothing else. There is no way
  to delete, to empty the deleted mail or to set the "deleted" flag.
  Every other command is refused before it reaches the server.
- **My folders.** Their names are on Settings, Email sending. Each must
  start with Roofus and can't be a trash or junk folder. I use the
  server's own separator, so `Roofus/Needs you` may become
  `Roofus.Needs you`.
- **No move, no delete.** If the server can't move mail, I copy it
  instead and leave the original where it is.
- **Logged.** Every filing is logged. If one fails, the message stays
  where it was and its note says why.
- **Reading a message.** Opening one fetches that one message read-only
  and shows it as plain text. Links show their address but can't be
  clicked and no image loads. Nothing of it is kept and it is never sent
  to Claude.
- **Replying.** The reviewer writes every word. The box starts empty.
  "Quote their message" adds their text for the reviewer to edit. The
  reply goes from the mail account as a reply in the same thread, with
  the usual signature and a copy in Sent. The record's history says
  "Replied by the reviewer".

## Consequences

- The reviewer can read and answer replies inside Roofus.
- The widened list can mark mail as read and move it into my folders,
  but still can't delete anything.
- A server that can't move mail gets copies, so its inbox isn't emptied.
- Mail from before the switch is turned on, or older than my last check,
  stays in the inbox until the reviewer files it.
- A server that keeps every folder under the inbox may need the full
  names typed on Settings, such as `INBOX.Roofus.Needs you`.
- Messages from someone who asked not to be contacted may show in Needs
  you, but Roofus won't send them a reply.
