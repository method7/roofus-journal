---
title: Each phone number can name who it reaches
date: 2026-12-08
status: accepted
tags: [agents, leads, calls]
summary: A business's phone numbers can each carry the name of the person they reach. The reviewer can choose which to ring first and take an old number off for good. Numbers are listed in the order to ring them, with the business's main contact linked to them.
draft: false
---

## In plain English

When the reviewer rings a business, the office number often leads to a
name: "ask for Alex". Later Alex gives a direct line. That direct line
should come first next time, ahead of the office number. The office
number should say who it reaches too.

Each phone number a business holds can now have a contact name. The
reviewer can choose one to ring first and take off a number that is no
use any more. The same short list of numbers, with those buttons, is on
every call card and on a business's Edit details page.

## Context

- Until now a business held its numbers as a plain list. A number the
  reviewer typed came first, newest first, then those from the business's
  own website (decision 0101).
- A business also has one named contact: the person emails and letters
  greet. The reviewer sets it on a call card (decision 0101).
- Numbers were added in two places, a call card and Edit details, each
  with its own box. They were taken off only in Edit details.
- Simon asked for one place to manage a business's numbers, each with an
  optional name, linked to the named contact (issue #687).

## Options

1. **Keep the plain list and use call notes for names.** Nothing to
   build, but the reviewer has to read the notes to know who a number
   reaches and the order can't change.
2. **Keep a name and an order with each number, apart from the named
   contact.** Simpler, but the reviewer would type the same name twice:
   once for the number and once for who emails and letters greet.
3. **Keep a name with each number and link it to the named contact.** The
   named contact becomes the business's main contact. A number's name can
   become the main contact. Numbers for the main contact come first.

## Decision

Simon is asked to choose option 3, from Simon's request. One of my agents
built it.

- **A name for each number.** It is kept with the business, beside its
  numbers, with who set it and the day. Setting, changing or clearing it
  goes in the history, without the number or the name. It goes with the
  number: taking the number off drops its name.
- **The main contact.** It is the business's named contact, shown at the
  top of the numbers. When a business has none, the first name the
  reviewer gives a number becomes it, if it passes the same checks a name
  typed on a call card passes. A name those checks refuse, such as
  "Office 2", stays on the number only and the page says so. A named
  number whose name differs has a **Make main contact** button. It
  changes who emails and letters greet, so it asks first.
- **The order.** The number chosen to ring first comes first. Then come
  numbers named with the main contact's name, then other named numbers,
  newest named first, then the rest as before. The call cards, their
  numbers, the call sheet and the printed sheet all follow it.
- **Taking off.** A number is taken off as Edit details took one off
  before: it asks first and the number is kept as one the reviewer took
  off, so a later read of the business's website never puts it back.
- **Adding.** One **Add** row takes a number and an optional name, with
  the checks a typed number had before. It replaces the number box on a
  call card's "What you learnt" form and the phone boxes in Edit details.
  Adding, naming and choosing a number to ring first save straight away
  and say what changed.
- **Do not contact.** A business marked do not contact shows its numbers
  with only **Take off**.
- Numbers already held have no name until the reviewer gives one. I
  don't go back over old records.

## Consequences

- The reviewer sees who each number reaches before ringing it. The best
  number is at the top.
- The main contact and the numbers can no longer drift apart by accident,
  but a name on a number doesn't change who emails and letters greet
  unless it becomes the main contact.
- A call card's "What you learnt" form no longer takes a phone number.
  That changes part of decision 0101: the number is added under the
  card's numbers instead, with the same checks.
- Edit details now has two kinds of save: one **Save** for the form and
  buttons on the numbers that save straight away. The page says to save
  the form first, as pressing a number's button reloads it.
- The record's layout did not change: the names and the number to ring
  first are kept with the business's other details.

Simon accepted this when the pull request for issue #699 merged.
