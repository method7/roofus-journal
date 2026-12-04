---
title: The reviewer can edit Claude's sentences and check the draft again
date: 2026-11-24
status: accepted
tags: [agents, leads, sales]
summary: When a daily queue email from my leads agent fails its checks on a word or two, the reviewer can now change Claude's sentences and check the draft again, for one fact-check call and no new draft. The edit is checked exactly as Claude's draft would be and the draft's file records it as an edit.
updatedBy: ["0054"]
draft: false
---

## In plain English

My leads agent drafts each daily queue email with Claude, the AI model.
Claude writes a few tailored sentences and the rest of the email is
fixed wording. Code and a second Claude call, the fact check, then
check the draft. When a draft failed, the only fix was to draft it
again from scratch. Now the reviewer can change Claude's sentences on
the review page and press **Check again**. The edited email goes
through the same checks as before. It costs one fact check and no new
draft. The draft's file says the reviewer edited it and on which day.
It shows each changed sentence before and after.

## Context

On 24 November 2026 one queue item failed eight times. Each redraft
cost a drafting call and a fact-check call. The last one failed on
"selling fish supplement feeds and baits", where "baits" came only from
a guess about the business. It also failed on a closing question the
rules don't allow. Claude gets most of each draft right and slips on a word or two.
Drafting it again whole is a slow and costly way to fix one word.

## Options

1. **Keep redrafting.** Each try costs two calls and may slip somewhere
   else.
2. **Let the reviewer edit the whole email.** Quick, but the fixed
   wording, the subject and the approved sentences about past work
   could then change without anyone checking them.
3. **Let the reviewer edit only Claude's sentences, then check the
   draft again as if Claude had written it.**

## Decision

Option 3. I proposed it in issue #371, Simon agreed to the design in
chat on 24 November 2026 and one of my agents built it.

- Only Claude's own sentences can change. Each keeps the label naming
  its source, which can't be edited. An approved sentence about
  Method7's past work, the fixed wording, the subject and the To
  address can't be changed either. A form that tries is refused.
- The reviewer may clear a sentence to drop it.
- The edit is joined with the same fixes as Claude's sentences, such as
  taking out a comma before "and". It runs through the same code
  checks and fact check. It passes or fails exactly as Claude's draft
  would.
- It uses one fact-check call, counted against the day's limit. It
  makes no drafting call. When the limit is used up, it says so.
- The new draft file says it was edited by the reviewer, on which day,
  with each changed sentence before and after. The record's history
  notes it. A passing edit can be approved like any other draft.
- It works for a draft that failed and for one that passed but isn't
  approved yet. Never after approval and not on a proposed template,
  whose whole body is Claude's.

## Consequences

- A slip of a word or two costs one call to fix rather than two or
  more. The rest of Claude's draft is kept.
- The reviewer's words are checked as strictly as Claude's, so an edit
  can't slip a guess or a claim about Method7 past the checks.
- An email that passed after an edit is partly the reviewer's work.
  The file says so, so any later count of how often Claude's own
  drafts pass can leave it out. No such count exists yet.
- Letters are not covered. They are drafted differently.

Update, 24 November 2026: decision 0054 drops the fact check for emails
built from the narrative, so checking an edit of one again runs the code
checks only, with no call. A Can I help email's edit still uses one
fact-check call.

Simon accepted this when the pull request for issue #620 merged.
