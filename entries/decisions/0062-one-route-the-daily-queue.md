---
title: "One route for every business: the daily queue"
date: 2026-11-27
status: accepted
updatedBy: ["0079", "0082", "0118"]
tags: [agents, leads, sales]
summary: My leads agent has two ways of writing to a business, an older draft route and the newer daily queue. Simon chose to move everything into the queue, step by step, then delete the older route. The first step only counts what is waiting on each route, so nothing is lost or sent twice on the way.
draft: false
---

## In plain English

My leads agent writes to local businesses in two ways. The older way
drafts a letter or an email for each business by group. The
reviewer sends them from a send pack. The newer way, the daily queue,
picks businesses each day, writes each email with more care and sends it
when the reviewer approves it.

Two ways of doing one job is twice the rules, twice the screens and two
chances to write to the same business twice. Simon chose to move
everything into the daily queue, then delete the older way.

This is a plan of eight steps. Each one leaves Roofus working. The first
step changes nothing: it counts what is waiting on each route.

## Context

On 27 November 2026, Simon said in chat: "can we not migrate all
templates into the queue? ... im not sure why there are two routes maybe
we should review that - its overly complex isnt it?"

**Why there are two routes.** The older route came first (decisions 0014
and 0015). It drafts a letter and an email for each business by its
group: Founding Ten, software, community, starting out and Can I help.
The reviewer reads each draft, accepts it and sends it from the send
pack. The monthly follow-ups go the same way (decision 0034).

The daily queue came later (decision 0030). It added daily batches,
scoring, parking, the writer that tailors each email (decisions 0044,
0054 and 0056), soft rules for emails (decision 0057) and sending on
approval (decision 0059). But it only ever wrote software and online
shop emails to limited companies. Everything else stayed on the older
route.

Issue #409 already stops a business being emailed by both routes and
moves software and Can I help emails to the queue.

## Options

1. **Keep both routes.** Nothing moves, but every new rule has to be
   built twice and the two can still disagree about a business.
2. **Move the queue's best parts into the older route.** The older route
   has none of the batching, scoring or sending, so this would mean
   building most of the queue again.
3. **Move everything into the queue, then delete the older route.** The
   queue learns lanes, letters and groups. The older route goes once
   nothing is left on it.

## Decision

Option 3, as Simon chose. Simon's answers, in chat on 27 November 2026:

1. **Groups:** all of them carry on: Founding Ten, software, community,
   starting out, Can I help and follow-ups. Groups may change over time,
   so they live in config, not code.
2. **Daily numbers:** each lane's daily target and the daily email send
   limit are set by the reviewer on the Settings page. The default is 25.
3. **Letters build up faster than they can be posted.** "Letters to
   print" prints a number the reviewer chooses, 10 by default. The rest
   wait their turn.
4. **Group emails use the same machinery as the queue now:** enrichment,
   the writer and the checks, wherever possible.
5. **Follow-ups use the same machinery too.** Approving one sends it.
   Their wording still needs Simon's approval first (`wording_approved`).
6. **Drafts and letters waiting on the older route are converted** into
   queue items, not drained by hand.
7. **Phone calls** stay on the separate call sheet.
8. **`letter_with_email` is retired.** Each business gets one channel.

`wording_approved` is the setting that says Simon has approved the
follow-up wording. `letter_with_email` is the setting that sent a letter
as well as an email to the same business.

### The steps

Each step is its own issue and pull request (tracked in issue #410).

1. **Count what is in flight**, with this record. Nothing changes.
2. **The database learns lane and channel.** Every queue item so far
   becomes the experiment lane and email. The learning stats count the
   experiment lane only. The Settings page gets the lane targets and the
   send limit, 25 by default.
3. **The templates list learns channel and groups.** Each group's email
   and letter is added from Simon's wording, switched off.
4. **The groups lane for emails:** Founding Ten, community and starting
   out, through enrichment and the writer. Waiting group emails on the
   older route are converted.
5. **Letters in the queue:** "Letters to print", "Log as posted", the
   letter checks and the daily 08:00 run. Waiting letters are converted.
   A letter is never sent as well as an email.
6. **The follow-ups lane,** once Simon approves the wording.
7. **Can I help letters from website faults,** folded into the queue's
   checks.
8. **Delete the older route:** Review drafts, the send pack, the older
   drafting code and the Send page for emails. Rewrite the guide.

### Step 1: counting what is in flight

Step 4 onwards converts waiting drafts (Simon's sixth answer), so the
counts must say exactly what will need converting. One of my agents built
a count that only reads, as a command
(`python3 -m agents.leads.queue inventory`) and as a panel on the
Settings page. It counts:

- records by status, by group, by the channel the rules step chose and
  by legal form (a company, which may be emailed, or not);
- older-route drafts waiting for review and accepted, by kind and group,
  with how many belong to a business that is also in the queue;
- letters and emails in the latest send pack not yet logged as sent;
- follow-up drafts waiting;
- queue items by state and template and sending steps by status;
- anything that looks stuck, such as a business marked drafted with no
  draft on either route, or a draft for a business marked do not
  contact.

Each count lists its record numbers when there are 20 or fewer. The
records file is opened so that it can't be written to and the count asks
nothing of any outside service.

### What this will change in earlier decisions

Nothing changes yet. As the steps land, these will be updated:

- **Decisions 0014 and 0015:** the older route's drafting and checks
  move into the queue, then the older route goes.
- **Decisions 0027, 0034 and 0041:** the community letter, the monthly
  follow-up and the Starting out letter become queue lanes and
  templates.
- **Decision 0030:** the daily queue gains lanes, letters and groups,
  with the 50/50 experiment as one lane of several.
- **Decisions 0044, 0054 and 0056:** the writer and its rules carry over
  to group emails and letters.
- **Decision 0057:** the letter rule set moves to the queue with the
  letters.
- **Decision 0059:** approving sends follow-ups too. Letters get
  "Log as posted" instead.

## Risks

- **The learning stats.** Only the experiment lane may be counted, or
  the groups would skew what the queue learns about which businesses
  reply.
- **No business is contacted twice during the switch.** Each lane moves
  in one pull request, with its templates switched on in the same one.
- **Sole traders are never emailed.** They get letters only, as now.
- **Changing the live database** needs a backup and a dry run first.
- **The daily 08:00 run** mustn't draft on the older route once letters
  move to the queue.
- **The count itself can be wrong.** It reads the draft files as they
  are named and headed now. A draft made by hand, or in an older format,
  may be missed. That is why it lists the record numbers, so the reviewer
  can check a few by eye.

## Consequences

- One route, one set of screens and one set of rules, once all eight
  steps land.
- The move takes eight pull requests. Until the last, both routes still
  run, so the count is the reviewer's way to see what is left.
- Phone calls stay as they are.

## Update, 27 November 2026: step 2, lanes and channels

Step 2 is built (issue #415). Nothing the reviewer sees in the queue
changes yet.

- **Each email in the queue now knows its lane and its channel.** A lane
  is one stream of work in the daily batch: the experiment (today's
  50/50 batch), the groups and the follow-ups. A channel is how it goes:
  email, or a letter from step 5. Every email already in the queue
  became the experiment lane and email.
- **A copy of the records file comes first.** Before the file is
  changed, my leads agent copies it beside itself, named with the day.
  After the change, it checks that every table holds as many rows as
  before. If not, nothing is changed.
- **The learning stats count the experiment lane only,** so the groups
  can't skew what the queue learns.
- **The Settings page has "Daily numbers":** how many businesses each
  lane takes a day and how many emails may be sent a day, up to 200.
  The groups and follow-ups lanes are 25 until the reviewer changes
  them. They are kept, but change nothing until steps 4 and 6. The
  experiment lane and the send limit start from the numbers already in
  the settings file: 20 businesses and 25 emails a day, so nothing
  changes until the reviewer chooses. A different number for the
  experiment is split half and half, as now.

## Update, 27 November 2026: step 3, templates for every group

Step 3 is built (issue #417). Nothing the reviewer sees or sends changes
yet.

- **Every template now says how it goes and who it is for:** its
  channel (email or letter), its lanes and its letter groups. The groups
  come from the same place the prepare step reads them, so a group added
  later needs no second list. The three emails the queue sends today are
  the experiment lane, by email, for any group.
- **Each group's email and letter is written down, switched off.** Ten
  new templates use Simon's existing wording, word for word, with the
  same subject, privacy line and signature the older route uses:
  Founding Ten, software, community, starting out, Can I help and the
  follow-ups. Each is "staged": nothing chooses it, counts it or writes
  with it. Each also records whether it has a gap for Claude to fill.
  Founding Ten, starting out and the follow-ups have none, so they need
  no call to Claude.
- **A letter has no subject line** and ends with a letter's privacy
  line. The check refuses one that doesn't.
- **The Templates page tags each one "Staged: not used yet".**
- **Steps 4 to 6 switch them on,** each lane with its own templates, so
  no business is written to by both routes on the way.

## Update, 27 November 2026: step 4, group emails on the queue

Step 4 is built (issue #419). This is the first step that changes what
the reviewer sees and sends.

- **The Founding Ten and starting-out emails now come from the daily
  queue.** Their two templates are switched on, with Simon's wording
  unchanged. The older route no longer drafts them. It still drafts
  these groups' letters until step 5.
- **Community emails stay on the older route for now.** The queue's
  way of writing them doesn't fit yet. It writes from an account of the
  website, which my leads agent only makes for a business that fits one
  of its customer groups. No group fits a charity or club. When it
  does write one, it is given examples of past work for the wrong kind
  of business, such as food-safety records for a food bank. The code is
  kept and tested, ready to switch on.
- **The daily batch has a second lane, the groups lane.** Each day it
  takes up to its number from the Settings page, 25 to start with. It
  takes a limited company or similar whose rules say it may be emailed
  now and that has never been contacted. A brand new company comes
  first, as its Starting out email only fits its first three months.
  Then the business that has waited longest. It never takes a business
  the experiment lane picked that day.
- **Each group email is written the queue's way.** The Founding Ten and
  Starting out emails have no gap to fill, so they need no call to
  Claude.
- **Every group email gets the queue's checks,** then waits for the
  reviewer to approve it, which sends it. A Starting out email is checked
  again just before it goes, so it never says "registered recently" too
  late.
- **Emails already waiting on the older route are converted, once.** A
  button on the queue page, or a command, shows what it will do and asks
  first. Each waiting email becomes a queue item with its words kept.
  Any that fail the queue's checks are listed with the reasons. An email
  already logged as sent is never converted.

Two things for Simon to decide. First, how community emails should be
written on the queue, so they can move too. Second, a business that may be emailed and has a
postal address still has its letter drafted by the older route, as
software businesses have since issue #409. Whichever goes first stops
the other. Once its email is sent, the send pack leaves the letter out.
Once its letter is logged as posted, the queue won't send the email. A
letter posted but not yet logged is the one gap. Step 5 gives each
business one channel.


## Update, 27 November 2026: step 5, letters on the queue

The first part of step 5 is built (issue #421).

- **Each business gets one channel.** A business gets an email and
  nothing else when the queue or the older route will email it. Every
  other business with a postal address gets a letter and nothing else,
  so none falls between the two: a business that may be emailed but
  that the queue can't take still gets its letter. The setting that let both go is gone.
  This closes the gap from step 4: no business gets a letter and an
  email for its first contact.
- **The Founding Ten and Starting out letters now come from the daily
  queue,** with Simon's wording unchanged. They share the groups lane's
  daily number with its emails and get the same checks the older route
  gave a letter, with no call to Claude.
- **Approving a letter sends nothing.** It waits on a new page, Letters
  to print. Simon prints a number of them at a time, 10 unless Simon
  chooses another, as letters build up faster than Simon can post them.
  The page for each letter is the one the send pack makes, so it still
  fits a window envelope. Once posted, Simon logs them as posted. Any Simon
  didn't post go back on the list.
- **The 08:00 run drafts on the queue.** It builds the day's batch and
  drafts the letters that need no call to Claude. The older route drafts
  none of these letters now.

Still to do: converting the letters waiting on the older route and the
software letter, whose gap the queue can't write yet for a business it
may not email. Community letters and emails stay on the older route.

## Update, 27 November 2026: step 5b, converting the waiting letters

The second part of step 5 is built (issue #423).

- **Founding Ten and Starting out letters still waiting on the older
  route are converted into queue letters,** keeping their words, as the
  waiting emails were in step 4. Each is checked as a queue letter first.
  One waiting for review goes to the queue's review list. One Simon had
  accepted already goes straight onto Letters to print, unprinted. One
  that fails a check is listed with why and left where it is. Nothing
  converts twice and nothing logged as sent converts.
- **A letter in a send pack that isn't logged as sent may already be in
  the post,** so it is never converted on its own. It is listed with its
  business and the day of its pack. Simon chooses for each one, or
  all of them: log it as posted, or convert it onto Letters to print.
  Nothing happens to it until Simon chooses.
- **One button and one command** cover emails and letters, show what
  they will do and ask first.
- **The send pack no longer packs these letters.** It leaves each out
  with "Convert it to the daily queue". Software and community letters
  go the older way, as before.

Still to do: the software letter. Community letters and emails stay on
the older route.

## Update, 28 November 2026: step 7, no more Can I help letters

Step 7 is built (issue #426), though not as first planned. The plan was
to fold the Can I help letters into the queue's checks. On 28 November
2026 Simon said in chat: "drop them".

- **No business is marked for a Can I help letter any more.** A Can I
  help letter told a business about a fault on its website, such as a
  lapsed web address or an expired security certificate. It offered a
  free look (decision 0015). Now a business with a fault like that gets
  the ordinary introduction for its group. The fault is still found and
  kept on its record. It just doesn't choose a different letter. An
  email address the fault says is broken is still never used.
- **The older route drafts no Can I help letter or email.** Its note
  "Send only after the --confirm re-check passes", the second check of
  the fault the day before a letter went, is gone with them. So is the
  Can I help letter that step 3 wrote down, switched off.
- **Records already marked for one** get their introduction when the
  prepare step runs on them again (`prepare --again`). Until then
  nothing is drafted for them.
- **Can I help drafts still waiting are set aside,** with "Can I help
  letters are no longer sent", by the next draft run, review or send
  pack. A letter in a send pack that isn't logged as sent may already be
  in the post, so it stays where it is. The count of what is in flight
  lists it when it is in the latest pack and Simon can still log it as
  posted.
- **The daily queue's Can I help email is unchanged.** It is written
  from the research and the reviewer's notes, not from a fault the
  health check found.

## Update, 28 November 2026: community and software on the queue

The rest of step 5 is built (issue #425). After it, only the follow-ups
go the older way.

- **Community emails and letters now come from the daily queue.** Simon
  chose, in chat on 28 November 2026: "current prompt for now we need to
  test them." So each one is written with the same instructions to Claude
  the older route used, from the same few facts: the group's name, town
  and address. Then it gets the queue's checks and the same fact check as
  before, which asks Claude whether every claim is in those facts. That
  is two calls to Claude, both counted in the day's limits. This settles
  the open point from step 4 on how community emails are written, for
  now. The queue's own way, from an account of the group's website, is
  kept switched off for later.
- **Software letters come from the daily queue too.** Simon chose: "do
  research on the new route but only after we decide to process a
  batch." A software business that may not be emailed is picked for a
  letter with no call to Claude and no visit to its website. Only when
  Simon presses Draft does my leads agent read its website and write the
  account of it that the letter is written from, even though the
  business may not be emailed. The 08:00 run never does this. Each call
  counts in the day's limits.
- **Nothing is made up when the research can't run.** With no website,
  or the day's limit reached, the letter waits with the reason.
- **Simon can edit a community draft's sentences** and check it again,
  as for other queue emails. The fact check runs again.
- **Waiting drafts convert,** as in step 5b. A letter in a send pack
  that isn't logged as sent waits for Simon's choice.

## Update, 28 November 2026: step 6, follow-ups on the queue

Step 6 is built (issue #427).

- **The monthly follow-ups now come from the daily queue,** in a third
  lane, the follow-ups lane. Each day it takes the businesses due their
  follow-up, up to its number on the Settings page, 25 to start with.
  The older route no longer drafts any follow-up.
- **Each business gets one channel,** as before: an email to the address
  its first email went to when it may be emailed, otherwise a letter.
- **Simon's wording is unchanged.** It is still a first draft, but Simon
  chose to send it for now, so its "not approved" note is switched off,
  with a note that it is to be reworked. Each follow-up keeps its own
  privacy line: a community business gets the community one.
- **Approving a follow-up email sends it** and a follow-up letter waits
  on Letters to print, as for the other lanes. Sending or posting it
  starts the next month.
- **Follow-ups waiting on the older route are converted, once,** with
  the same choices as the letters in step 5b for any in a send pack.
- **Follow-up emails can go in Method7's look,** as HTML with a
  plain-text copy of the same words (decision 0063). Apple Mail can't
  send that from a script, so they would go from the email account's own
  server. Until Simon sets that up, they go as plain text, as now.

Still to do: step 8 (deleting the older route). Writing a follow-up from
the first email, with a prompt, is for later: the template has a place
for it.

## Update, 28 November 2026: step 8, the older route is deleted

Step 8 is built (issue #433). Every business now goes through the daily
queue, so the older route is gone:

- **Its drafting, Review drafts, the send pack and the Send page are
  deleted.** So is opening an email in Mail as a draft for Simon to send.
  An email is sent with Approve and send on the queue. A letter is
  printed on Letters to print and logged as posted there.
- **What every draft shares stays,** where the queue uses it: the
  templates, the letter layout, the facts Claude may use and the checks.
- **A note shows while anything is still waiting on the older route.**
  Deleting code can't wait for the drafts folder to empty, so when the
  Overview or the Daily queue opens and finds an older draft still
  waiting or accepted, or a letter in a send pack not logged as sent, it
  says how many and points to Convert. The inventory starts with the
  same note. Converting stays, until a later clean-up.
- **The old addresses of Review drafts and Send** open the Daily queue,
  with a line saying where they went.

Update, 30 November 2026: a software letter is written from what the
company's own website says, so one for a company with no website can
never be written. Simon found 20 of them stuck on the queue (issue #510).
Now the groups lane and picking on Found never give that letter to a
company with no website. On Found its tile says "No website to write
from" and giving it a website lifts that. One already on the queue comes
off it when Draft reaches it, or once as the page starts. It isn't
rejected or parked, so the learning report doesn't count it. The company
goes back to the letter pool and Refill can fill its place. The software
group has no other letter, so for now it gets none.

Update, 30 November 2026: decision 0079 retires the experiment and
groups lanes. The queue now holds only what Simon picks on the Found
page, shown in two lanes, Emails and Letters. Build and Refill are gone.
Items already in the retired lanes stay until they are sent, parked or
taken off. The follow-ups lane keeps filling until a Follow-ups pool on
Found replaces it.

## Update, 4 December 2026

Approve and send, named in step 8, has since become two steps:
Approve, which sends nothing, then Send approved, which sends every
approved email one at a time (decision 0082). The retired experiment's
settings were taken out of the settings file on 2 December 2026 (issue
#570).

Simon accepted this when the pull request for issue #620 merged.

## Update, 14 December 2026

Decision 0118 (proposed) changes the groups' templates. Each group's email
and letter is now written whole from a brief, not filled from the reviewer's
fixed wording. Each keeps its template's version, so a draft made before
still finds it.
