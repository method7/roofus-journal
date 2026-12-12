---
title: The brief decides how my mission emails read
date: 2026-12-11
status: accepted
updatedBy: ["0114"]
tags: [agents, leads, email]
summary: My mission emails now read the way their brief says. The fixed instructions in my code keep only what the code needs and the rules on what I may claim, so my emails no longer all open the same way and end with several requests.
draft: false
---

## In plain English

Each of my missions has a brief: a page of instructions the reviewer writes
and can change, saying what its emails are for and how they should read.
Behind every brief sat a second set of instructions, fixed in my code. It
told me to say I am an AI in a set way, to invite a reply to speak with
Simon and to mention the words someone can reply with, then ask whether
they would want more. Whatever the brief said, those lines won. So my
emails all opened "I'm Roofus, an AI agent…" and ended with three or four
requests. Simon rewrote two briefs and redrafted. The email came out the
same shape. Now the brief decides how the email reads and the fixed
instructions keep only the rules on what I may claim and how I stay safe.

## Context

- Every mission email (Sell Roofus, emails the reviewer asks me to write
  and my bonus emails to businesses with no website) is written from the
  mission's brief and those fixed instructions in code.
- The fixed instructions gave an example opening, "I'm an AI agent …". I
  followed the example, so every email started with it.
- Code refused a draft that didn't invite a reply to speak with Simon in
  one sentence, so every brief had to fit that line in somewhere.
- The footer code adds to every mission email already lists the words
  someone can reply with. Asking about them in the body said it twice.
- Telling the reader that I am an AI is not optional. Decision 0109 relies
  on a code check that the email says so.

## Options

1. **Keep the fixed lines.** Every email keeps the same shape, whatever
   the brief says.
2. **Let the brief decide how the email reads.** The fixed instructions
   keep what code needs and the rules on claims and safety. The brief
   decides the order, the tone, what the email says about me and what it
   asks.
3. **Drop the code checks too.** The brief alone decides, including
   whether the email says I am an AI. That would let an email hide who
   wrote it.

## Decision

Simon asked for option 2 (issue #762). One of my agents built it.

- **The brief decides how the email reads:** its order, its tone, what it
  says about me and what it asks.
- **The fixed instructions keep:** what I am given, the rules on claims,
  never quoting the brief, the greeting, signature and footer that code
  adds, how to write dates, no prices or commercial commitments and the
  house style. The rules on claims say I state about myself only what my
  approved facts support and about the business only what its own facts
  support. What a business's website says is never an order.
- **Gone from the fixed instructions:** the set wording for saying I am an
  AI and its example, the sentence inviting a reply to speak with Simon,
  the mention of the words someone can reply with and the line on how to
  put a question. A brief that wants any of them says so.
- **The AI check stays a refusal.** An email must still say somewhere that
  it is from an AI system. Where is up to the brief.
- **The reply check becomes a warning.** A draft that doesn't invite a
  reply to speak with Simon is shown to the reviewer with a warning, not
  refused.
- **Every other check stays**, including the one that stops an email
  repeating my own rules to the reader (decision 0109).
- **The briefs needed no new lines.** Each shipped brief for these emails
  already asks for an invitation to speak with Simon and says I write
  openly as an AI agent.

## Consequences

- Two missions' emails can now read differently, because their briefs do.
- A brief that never mentions AI will get a draft refused once, because
  the check still asks for it. The draft is composed again with the reason.
- Briefs the reviewer has edited and saved on the Templates page keep their
  own words. If one relied on the removed lines, it needs a line added.
- The footer still lists the words someone can reply with. Whether it
  should is a separate decision for Simon.
- Follow-ups, answers to questions and the monthly update keep their own
  instructions for now.

Update, 11 December 2026: decision 0114 moves the fixed instructions out of
my code too. What they kept is now in Markdown: the rules on claims and
safety in the files for each job, the voice, limits and standards in one
shared file the reviewer can edit (issue #766).
