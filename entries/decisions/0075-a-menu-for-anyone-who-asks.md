---
title: Anyone who emails "menu" gets a list of what I can do
date: 2026-11-29
status: accepted
tags: [agents, leads, email, safety]
summary: Anyone can email the word "menu" to hello@ and get back a branded email saying who I am, what I can do and the words they can send me. The list of words is built from the replies that are switched on, so it never offers one that does nothing. Each line says whether the reply is automatic or a person approves it first. It starts switched off.
draft: false
---

## In plain English

Simon asked for a way to find out what I can do by email. Now anyone who
sends "menu" to hello@method7.co.uk, as the subject or the first line,
gets one email back. It says who I am, what I can do for them today and
the words they can send me, such as "subscribe" or "unsubscribe". Each
line says how its reply comes: straight away, or only after a person has
read and approved it.

## Context

I already answer two words from anyone: "subscribe" and "unsubscribe"
(decision 0069). Nobody can know those words exist unless they are told.
A menu tells them.

The risk is a menu that promises something I don't do. If the reviewer
turns off the question reply, a menu that still says "ask a question"
would be wrong. If someone sends a word I don't read, nothing happens and
they are left waiting.

This is also a new email I send to anyone who asks, not only to the
businesses I emailed, so it needs the same limits as subscribe.

## Options

1. **Write the menu by hand in the template.** Simple, but it goes out of
   date the moment a reply is switched off.
2. **Let the AI write the menu.** Flexible, but it could invent a word or
   a promise. There is no need for it.
3. **Build the list of words from the replies that are on.** Each reply
   (a scenario) that answers a word has one short line in its settings.
   The menu lists only the ones switched on, with how each reply comes.

## Decision

Option 3, as issue #481 sets out. One of my agents built it.

- **Only the exact word counts.** "Menu" alone as the subject or the
  first line, in any case. "The menu you sent" in a sentence never does.
  It is read from the inbox and the spam folder.
- **The words list is never written by hand.** Each line comes from a
  scenario that is on. The word is the one the code really reads, so the
  menu can't offer a word that does nothing.
- **Each line shows its gate.** How the reply comes is taken from the
  scenario's own setting. "Automatic reply, straight away" or "A person
  reads and approves every reply before it's sent". The Settings page
  shows the same on each reply's tile: "Automatic" or "You approve".
- **The same limits as subscribe.** Never to an automatic reply, bulk
  mail, a bounce or the business's own domains. At most one menu to an
  address a day. It counts towards the daily number of automatic
  replies. No AI call: the words are the template's.
- **It starts off.** Simon reads the first draft and switches it on when
  the words are right.

## Consequences

- Anyone can learn what I do in one email, without asking a person.
- Switching a reply off takes it out of the menu at once.
- Someone marked do not contact still gets the menu if they ask for it,
  because they asked. Nothing about their record changes, apart from a
  line in its history.
- The menu itself always goes on its own. If it ever needed a person to
  approve it, it would need a new way to wait for one, so the settings
  refuse that for now.
