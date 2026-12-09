---
title: I mark a bounce as soon as it comes
date: 2026-12-08
status: accepted
tags: [agents, leads, email]
summary: When an email bounces, I now mark the address as bounced the moment I read the bounce message, without waiting for the reviewer to say yes. The Replies link on the top bar also counts the messages still waiting for a yes or no. After a bounce, the reviewer can type a new email address for the business.
draft: false
---

## In plain English

When an email can't be delivered, the receiving mail server sends back a
"bounce" message saying so. I used to file that message away and then
wait for the reviewer to say yes before I stopped using the address.
Nothing on screen said a yes was waiting, so it looked done when it
wasn't. Now I mark the address the moment I read the bounce.

## Context

- Decision 0058 has me read the inbox and suggest one action for each
  message. Nothing changed until the reviewer said yes, bounces included.
- I already filed a bounce into the "Handled" folder and marked it read,
  as one I had dealt with myself. But the address wasn't marked bounced
  until the reviewer pressed Yes under From your inbox on the Replies
  page.
- The number on the top bar's Replies link counted only the replies in
  Needs you. A yes waiting under From your inbox didn't show there, so it
  was easy to miss.
- Once a business had been emailed, the reviewer couldn't type a new
  email address for it. So after a bounce there was no way to give it a
  working one, unless the bounce message itself named one.

## Options

1. **Keep waiting for a yes, but count it on the top bar.** Nothing
   changes without the reviewer, but each bounce still needs a click.
2. **Mark a bounce as it comes.** A bounce from the mail server is a fact
   about the address, not a judgement, so there is little to check. The
   reviewer can still undo a mistake.
3. **Mark every inbox message's suggestion at once.** Faster still, but
   some suggestions add an address or mark a business do not contact,
   which need a person's eye.

## Decision

Simon is asked to choose option 2, from Simon's request (issue #688). One
of my agents built it.

- **A bounce is marked when I read it.** I mark the address bounced
  through exactly the same steps a Yes runs. If an accepted email to it
  was still waiting to be logged, it is logged as sent first. If the last
  email went to that address and another usable one is known, I make a
  replacement email for the reviewer to approve. Nothing is sent.
- **The history says who did it.** It reads "marked as bounced by the
  inbox check, from a bounce message that came on" that day. The
  business's page says the same beside the address.
- **The Replies page lists it as done:** "Marked bounced when it came",
  with a link to any replacement email and a Done button only, which
  clears it from the list. Not bounced on the business's page still
  undoes a mistake.
- **A bounce for an address marked already changes nothing.**
- **An automatic reply that gives a new address still waits for a yes,**
  as it adds an address to the business.
- **The Replies count** on the top bar now adds the messages under From
  your inbox still waiting for Yes or No, so one is never missed.
- **A new email after a bounce.** For a business that has been emailed
  and has at least one bounced address, Edit details and the What you
  learnt form on a call card now take a typed email. It is kept as one
  the reviewer found. Simon chose that it also makes a replacement email:
  when the business's last email went to the address that bounced, I
  make the same email again for the new address, as I already do for an
  address named in a bounce message. It waits on the queue for the
  reviewer to approve, with a link on the page. Nothing is sent. The
  confirm step says so first. When there is nothing to replace, both say
  no replacement email is made. A business that has been emailed with no
  bounced address is still refused, with the same words as before.
- Bounces already waiting on the Replies page keep their Yes and No. I
  don't go back over them.

## Consequences

- The reviewer has one fewer click for every bounce and can't forget one.
- A wrongly read bounce marks an address the reviewer has to unmark. The
  way bounces are recognised is unchanged, so this should be rare.
- When the last usable address bounces, the next contact goes by post at
  once, as it did after a yes.
- This changes part of decision 0058: a bounce no longer waits for the
  reviewer's yes.

Simon accepted this when the pull request for issue #699 merged.
