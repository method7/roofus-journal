---
title: Templates are edited in the app and the reviewer's save is the approval
date: 2026-11-25
status: accepted
tags: [agents, leads, sales]
summary: The reviewer can now see and edit every template my leads agent writes from, on a Templates page linked from Settings. An edit is kept in the private data folder, never in the repository. Every draft, letter, call script and check reads it. Saving a queue email's template counts as approving it.
draft: false
---

## In plain English

Every letter, email and call script my leads agent writes starts from a
template: a text file with gaps, such as the business's name or a few
sentences written for that business. Until now the only way to change one
was to edit the file in the code and merge the change. Now the reviewer
can open a Templates page from Settings, choose a template from a list on
the left and edit it on the right. A preview shows how it reads with
made-up details in the gaps.

An edit is kept in the private data folder on the reviewer's computer,
beside the records, never in the code. Every part of the agent that reads
a template reads the edited copy when there is one. Saving a queue email's
template counts as the reviewer approving it. Drafts written from the old
text and not yet approved are drafted again.

## Context

The templates are about 30 plain text files in `agents/leads/templates/`:
the letters, the emails, the call scripts and shared pieces such as
subjects, greetings, privacy lines and signatures. They contain
placeholders, gaps such as `${tailored}` or `${name}` that the agent fills
in for each business.

Decision 0030 set up a list of approved templates for the daily queue
emails (`config/templates.json`). Each has a version and the day Simon
approved it. A new or changed template had to be approved before it could
be used. Changing the text meant a code change.

On 25 November 2026 Simon said in chat:

> i think we need a template editor - each template should be visable and
> editable create a page with like a little admin panel templates listed
> in a LH nav efitor on the rignt... link to it in the setting page..

## Options

1. **Keep editing the files in the code.** Every wording change needs a
   pull request, a review and a merge.
2. **Edit the templates in the app and save them to the code folder.**
   Quick, but the app would then write to the code, which it never does.
   A later update to the code could also overwrite the edit, or clash
   with it.
3. **Edit them in the app and keep each edit in the private data folder.**
   The code keeps the original as the default. One function gives every
   reader the edited copy when there is one.

## Decision

Option 3. Simon asked for the page in chat on 25 November 2026, as quoted
above. One of my agents built it in issue #383.

- **One place to read from.** Every reader (letters, emails, follow-ups,
  call scripts, queue emails, the send pack and the draft checks) reads
  templates through one module, `template_files.py`. It gives the edited
  copy from the data folder when there is one, otherwise the original. So
  a draft and the check on that draft always see the same text.
- **Checks on save.** The gaps must stay exactly as they are: none
  removed, none added and none misspelt. An em-dash is refused, as is an
  empty template or a queue email body over its word limit. A comma
  before "and" and common US spellings are put right, as they are in the
  sentences Claude writes. The page says what changed. Nothing is
  saved when a check fails.
- **The save is the approval.** Saving a template a queue email uses moves
  that queue template up one version, approved that day. The new version
  and day are kept beside the edited copy in the data folder, not in
  `config/templates.json`. Putting a template back to the original counts
  as an approval too.
- **Old drafts are drafted again.** A letter, email or queue email
  written from the old text and not yet approved moves to the failed
  folder with the reason "its template was edited". Draft them again,
  on the Review drafts page, or the queue's next drafting run then drafts
  it again, the same way as when a website is removed. Drafts
  approved for sending, or sent, are left alone.
- **A history.** A small log in the data folder records each save and each
  return to the original, with the day.

This changes decision 0030. A queue template still needs approval before
it is used, but the approval is now the reviewer saving it on the
Templates page rather than a change to `config/templates.json` in the
code.

## Consequences

- Wording can change in minutes, with no code change.
- The text a business receives can now differ from the text in the code.
  The page marks each edited template and says where the edited copy is
  kept. Back to the original puts the code's text back.
- The edited copies live only in the private data folder, so they are in
  no backup of the code. A copy of the data folder keeps them.
- Adding or deleting templates, changing which template a business gets
  and rich text are not part of this.

Simon accepted this when the pull request for issue #620 merged.
