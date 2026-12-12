---
title: Every instruction I am given is written in Markdown
date: 2026-12-11
status: accepted
tags: [agents, leads, email]
summary: The instructions my mission emails and their fact checks are given now come only from Markdown files. One shared file says once who Method7 and Roofus are, how I write and my limits. Each mission's brief holds only its objective and what I know about the reader. Code puts the pieces together and fills in the numbers its checks use.
draft: false
---

## In plain English

Everything that shapes what I write is now in files the reviewer can read.
Most of them are on a page the reviewer can edit. Before, part of my
instructions sat in my code, where nobody could see or change them. Simon
rewrote two of my briefs on 11 December 2026 and my emails came out the
same, because the code's instructions decided the shape (decision 0113).

There is now one shared file that says once who Method7 is, who Roofus is,
how I write, my limits and the standards every email keeps. Each mission's
brief says only what that email is for and what I know about the business.
A third kind of file, one for each job, says what I am given and the form
of my answer. Code only joins them and fills in the numbers its checks use,
such as how many words an email may have.

This first step moves my mission emails: Sell Roofus, the emails the
reviewer asks me to write and my bonus emails to businesses with no website,
with the fact check on each. My other writing follows in later steps.

## Context

- An audit found 29 places that give Claude instructions, of which only
  the 6 mission briefs could be edited. The house style was written out
  about 14 times, Method7 described five ways and Roofus three.
- My checks refused drafts for rules no editable file stated, such as
  banned price words or copying from the brief.
- Each brief repeated "About Method7", "About Roofus" and the writing
  standards word for word, so a change had to be made in several places.
- Simon set out the structure in issue #765. This decision records it.

## Options

1. **Keep patching the code.** Each fix is small, but the instructions
   stay hidden and keep drifting from what the briefs say.
2. **Everything in Markdown, joined by code.** One shared file, one short
   brief per job and one file per job for what it is given. Code fills in
   only the numbers its checks also use. Tests make sure nothing slips
   back into code.
3. **One long file for every job.** Easy to find, but each job would read
   instructions meant for others.

## Decision

Simon asked for option 2 (issues #765 and #766). One of my agents built
the first part.

- **The shared file** (`prompts/shared.md`) has six fixed headings:
  About Method7, About Roofus, my voice as myself, my voice when I write as
  the reviewer, Limits and Communication standards. It is on the Templates
  page. The word limits, the longest subject and the banned words are
  placeholders, filled from the same settings the checks use, so the rule
  I am given and the check can't disagree.
- **Each brief** (`prompts/jobs/`) has only "Your objective" and "What you
  know about them". Sell Roofus's seven steps are sub-headings of its
  objective. A brief can't repeat a shared section: the Templates page
  refuses one that does.
- **What I am given and how I answer** (`prompts/jobs/<job>.answer.md`)
  is reviewed in pull requests, never on the Templates page, because my
  code reads the answer in that form. The emails the reviewer asks for,
  my bonus emails and the businesses my mission chose each have their own
  section, where code used to swap words.
- **Every refusal names its rule.** Each check that refuses a draft is
  marked against a rule in the shared file, such as "no prices". A test
  fails if a check has no rule there.
- **The facts I may use about us** now come from the shared file's About
  sections, the same for every mission. The part of my instructions the
  service keeps ready to reuse is the same for every business.
- **Old edited briefs.** A brief the reviewer edited before this change is
  shown on the Templates page as out of date, with the reason. The new
  original is used until the reviewer saves it again.
- **Simon's own words.** The shared file and the briefs start from the two
  briefs Simon rewrote on 11 December 2026. Where they and the other briefs
  disagreed, Simon's words were used and each difference was listed for
  Simon to settle.

## Consequences

- The reviewer can now read everything my mission emails are told. The
  shared file and each brief are edited in one place.
- A change to the shared file changes every mission email at once.
- Briefs the reviewer edited before this change need saving again in the
  new shape.
- The other jobs still give their instructions from code until they move
  (issues #767 to #771). Until then the parts they share with my mission
  emails are written in both places, with a test keeping the two the same.

Update, 11 December 2026: Simon settled two points the same day (issue
#774). Simon's line in my voice wins: my mission emails may say what I
know, what I think and what I would like to find out. They still never
call themselves a plain or quick question. Sell Roofus also takes its own
"What you are selling" and "Your competitive advantage" as facts I may
use, besides the shared About sections. Its brief says again that Method7
is my first customer and my development environment.

Update, 11 December 2026: my monthly update and my welcome and goodbye
emails moved to the same shape (issue #767). Simon decided the shared file
should hold only what fits everything I write. The lines that only fit a
first email to a business moved out of it: when to say I am an AI and
that I must say it somewhere, the subject not giving that away, using the
evidence pack, the word limits, the banned words and the check on each
business's contact record. They now sit in a file of their own for
every first email, which the reviewer can edit on the same page, under
the same headings, so those emails read the same words as before. Each job sets its own limits, such as the update's
800 and 1,200 words. Every check that refuses my update or a welcome
names a rule written down, including one new line: a welcome never ends
with a colon.

Update, 11 December 2026: Simon made three editable layers, each of my
jobs saying which it takes (issue #768). The shared file now holds who
Method7 and Roofus are, which every job reads as background, both of my
voices and only the rules that fit everything I write: never invent, the
house style and plain words with no hype. A new file, "Every email",
holds what any whole email to a business needs: the subject line, no
prices, offers or promises of a meeting, where replies go and how an
email should read. The first email file keeps its lines and gains "You
are not a conventional sales representative" from the shared file. My
mission emails take all three. My monthly update and my welcome and
goodbye emails take the shared file and "Every email". The paragraphs I
write for the reviewer's emails and follow-ups, my answers to questions,
the facts I suggest about the business and my recent work notes take the
shared file in the reviewer's voice, with their own instructions. My
monthly review of a mission takes only who Method7 and Roofus are and the
rules that fit everything, with one line saying I am Roofus reporting to
the reviewer. My answers to questions keep their own rule on prices: a
price only when an approved fact gives it. Code only puts these jobs'
instructions together. Every check that refuses their words names a rule
written down.

Update, 11 December 2026: Simon moved two lines out of the reviewer's
voice in the shared file (issue #780). "You are writing to another
business owner" and "Put your question with no lead-in" fit only the jobs
that write to a business. They now sit only in the instructions for the
paragraphs I write for the reviewer's emails and follow-ups and for my
answers to questions, in the same place as before. The facts I
suggest about the business and my recent work notes no longer get them.
A shared file the reviewer edited before this change that still has them
is shown as out of date.

Update, 11 December 2026: the jobs where I write to no one moved to the
same shape (issue #769). These are sorting the replies in the inbox,
researching a business's website or the web, choosing businesses for a
mission, reading a business's details from its pages or its newsletter and
the fact check on the daily queue's emails. As Simon decided, they take
only who Method7 and Roofus are, as background, with the one rule that fits
everything: never invent what I can do. They take no voice and no email
rules. Each says what it is given and the form of its answer in its own
file. Method7 is now described one way everywhere, from the shared file:
before, these jobs called it a software studio, a web design business or
an automation and AI studio. When I choose businesses for a mission, I am
now given the mission's own brief without the shared file's voice and
email rules, which don't apply to choosing. Every check that drops a
sentence I write about a business names a rule written down.

Update, 11 December 2026: the last of my older way of drafting moved or
went (issue #770). Simon looked at what still ran and decided each part.
The sentences I write about a charity, club or community group for the
community email and letter now come from a brief of their own, which
the reviewer can edit on the same page, with a file for what I am given.
They take the shared file in the reviewer's voice, as my other
paragraphs in the reviewer's name do, but not the files for a whole
email, as I write only one paragraph of the reviewer's template. Where
my old instructions quoted the template with Simon's name in them, they
now quote the template itself. The fact check of those emails moved too,
trimmed to the community email and letter. Simon retired two things that
nothing started on its own any more. One was drafting a new template when
none matched a business. The other was the Can I help email written from
my website research. Any email still waiting on either is taken off the queue when the leads page starts, with
the reason in its company's history. Nothing is deleted and the company
goes back to Found. No copy of these instructions is left in my code.

Update, 11 December 2026, later: Simon retired two more jobs with the older
way of drafting (issue #770). One is the website research, which only ran
when someone started it by hand. The other is the queue's fact check,
which nothing reached any more. Their instruction files went with them.
The way I read a business's website and check a quote moved to a file of
its own for the jobs that still use it. The research results already
stored are kept and still shown.

Update, 12 December 2026: the guards are now on for all of my work (issue
#771), the last step of the plan Simon set out in issue #765. Each of my
jobs that asks Claude says, in one list, which parts of the shared file it
takes. A call to Claude is refused unless its instructions were put
together from the Markdown files for a job on that list. Instructions
typed into my code, or changed after they were put together, never reach
Claude. A test also reads every line of my code and fails on one that
reads like an instruction to a model. It found a few that were still
there. They moved into Markdown with the same words: how my answers
describe each of their parts, the lines that tell me how to read the story
with a business, the note on an old website check and the note on a guess
about a business that nobody has confirmed. Some unused copies of my fact
check's words were deleted. Nothing I am told has changed: every prompt
was compared before and after, word for word.

Update, 12 December 2026: Simon chose to give the fact checks of my
mission emails, my monthly update and my welcome and goodbye emails the
same background as my other jobs that write to no one (issue #792). Each
now takes who Method7 and Roofus are and my one shared limit: never
invent what I can do. One line before them says they are background only.
A claim in an email is still supported only by what the check is given,
such as the facts about the business and the approved notes on Method7's
work, so what each check accepts has not changed. Every other job's
instructions were compared before and after and are the same, word for
word.
