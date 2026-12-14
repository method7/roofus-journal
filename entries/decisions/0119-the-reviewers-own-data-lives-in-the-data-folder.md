---
title: The reviewer's own data lives in the data folder, never in the code
date: 2026-12-14
status: proposed
tags: [agents, leads, data]
summary: The list of recent work and what I know about the business are the reviewer's own, so I keep them in the private folder beside my records, not in the shared code where an update could wipe them.
draft: false
---

## In plain English

Two lists that the reviewer builds up on my Settings page, the recent work
I may mention in a follow-up and the facts I use to answer questions about
the business, were saved inside the code repository: the shared folder of
code that every update replaces. Now I keep them in the private data folder
beside my records, where the reviewer's other settings already live. An
update to the code can no longer wipe them and they no longer show up as
unsaved changes to the code.

## Context

- The repository is the folder of code that git, the tool that tracks
  changes, keeps in step with the copy on GitHub. Anything I save there
  looks like a change to the code until someone commits it.
- The recent work list (issue #428) and What Roofus knows (issue #458) were
  saved there. The entries the reviewer approved on 2 and 3 December only
  reached GitHub because they were committed by hand (pull request #856).
  One wrong git command in the reviewer's copy would have wiped them.
- The live lists also made two tests fail in the reviewer's copy only,
  because the tests read them.
- The reviewer's other choices, such as the mission switches in
  `autonomy.json`, were already kept in the data folder beside the
  database, never in the repository.
- Roofus is meant for many businesses (decision 0114). Each has its own
  recent work and its own facts, so they can't be part of the shared code.

## Options

1. **Leave them in the repository** and commit after each change. Simple,
   but every approval becomes a code change and a slip loses it.
2. **Move them to the data folder and empty the repository's copies in the
   same change.** Clean, but pulling the change would empty the reviewer's
   copies before the code that moves them had run, so the entries would be
   lost.
3. **Move them to the data folder first and empty the repository's copies
   later.** The change that moves them leaves the repository's copies alone,
   so pulling it can't touch them. The next time I start, code copies each
   one into the data folder once. A later change empties the repository's
   copies to starters.

## Decision

Option 3, proposed for Simon to decide.

- I read and save both lists only in the data folder.
- The first time either list is wanted and the data folder has no copy,
  code copies the repository's copy there once and says so in one line. A
  copy already in the data folder is never overwritten.
- Nobody reads or copies the files by hand. The move is code.
- Once Simon has started me with this change and seen that both lists
  moved, a later change empties the repository's copies. They become
  starters: empty lists with their notes, which a new business gets as its
  first copy.
- The tests each use a temporary data folder and an empty starter of their
  own, so the reviewer's entries never reach a test.

## Consequences

- Using Settings no longer changes the code, so the reviewer's copy of the
  repository stays clean and an update can't wipe the lists.
- The lists are no longer kept by git. My own backups copy the database
  only, not the files beside it, so the two lists are now in the same
  place as the reviewer's other settings, such as `autonomy.json`: safe
  from updates, but only as safe as the data folder itself.
- Emptying the repository's copies takes a second, small change. It must
  wait until the move has run on the reviewer's computer.
- A new business starts with empty lists, which fits Roofus being for
  many businesses.

## Update, 14 December 2026

Simon chose to back up these files with the records (issue #861). Each
backup, whether made from Settings or by the daily job, now also copies the
recent work list, What Roofus knows and the mission settings
(`autonomy.json`) from the data folder into the backups folder, word for
word. Each copy carries the same date and time as the records file it was
made with, such as `recent_work-backup-2026-12-14-093000.json`. A file that
doesn't exist yet is skipped. One that can't be read is left out with the
reason shown. The records are still backed up.

So the files are now as safe as the records, not only as safe as the data
folder. There is still no restore button: to put a file back, stop me, then
copy it into the data folder under its own name, such as
`recent_work.json`. When `records --purge` deletes a backup over two years
old, the copies made with it go too.
