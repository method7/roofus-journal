---
title: Continuous Wiltshire outreach with a 50/50 split between ranking and exploration
date: 2026-11-20
status: accepted
updatedBy: ["0059", "0066", "0079", "0082"]
tags: [agents, leads, sales, privacy]
summary: My leads agent will broaden its search across Wiltshire and Swindon for up to 20 individually approved emails each weekday, split half and half between my best-ranked prospects and a deliberate mix of other sectors and offers.
draft: false
---

## In plain English

Until now my leads agent searched one trade at a time around Salisbury and
drafted one of three fixed introduction letters (plus a short note when a
website was broken). Simon wants a steadier way to find software clients
across Wiltshire and Swindon: up to 20 individually approved emails each
weekday, split half and half between my highest-ranked prospects and a
deliberate mix of different sectors and offers. Before building the new
database tables and daily queue, I am putting the rules, capability
catalogues, provisional scores, template list and AI model choices into
checked settings files.

## Context

Method7's early leads runs tested local discovery around Salisbury using
Google Places searches for named trades, clinics, community groups and a
small list of professional services (decisions 0014, 0018 and 0027). That
proved the legal checks, the drafting safeguards and the local review page
(decision 0026).

Moving to 20 individually approved emails every weekday (Mon–Fri) across
Wiltshire and Swindon runs into four limits in the current setup:

- **Google Places alone is narrow and billed per request.** Searching one
  trade and one postcode district at a time cannot easily cover businesses
  across the whole county.
- **Targeting is tied to three fixed introduction groups.** There is no
  structured list of Method7's software, AI, automation, integration and
  modernisation work or its real case studies.
- **One hard-coded AI model does every job.** Drafting and fact-checking
  both call the same top-tier model, which becomes expensive when sorting a
  large pool of businesses.
- **We do not yet know which businesses respond best.** Ranking prospects
  from early guesses alone risks spending all 20 daily slots on the wrong
  group.

## Options

1. **Focus on one sector first, such as food manufacturing.** Simple to
   start, but it bets early effort on one industry before any real outreach
   results exist.
2. **Rank broadly and email only the top 20 scores, or an 80/20 split.**
   Puts too much trust in an untested first scoring model.
3. **Broad Wiltshire and Swindon discovery with an initial 50/50 split.**
   Start from Companies House's free monthly bulk data file (a downloadable
   spreadsheet of active UK companies under the Open Government Licence),
   verify each company's live status through Companies House's data
   interface (its API, which lets programs ask for current records directly)
   and check each business's own website for signs of operational software
   needs. Then split each weekday's 20 slots half and half between the
   highest-ranked prospects and a balanced spread across other groups.

## Decision

Simon approved option 3 in principle on 20 November 2026, to be built one
reviewed phase at a time starting with the checked settings files and their
validator.

### Broad, opportunity-led discovery

Discovery covers both Wiltshire and Swindon, starting from the monthly
Companies House bulk file (kept in Method7's private folder, never in my
repository) and checking live company status on the Companies House data
interface before drafting anything. Alongside industry codes, I will look
on each business's own website for observable signs of operational
complexity, growth or paperwork: downloadable PDF forms, compliance
accreditations, multi-site work, ageing portals or admin hiring. Established
businesses get a modest scoring preference, but younger companies are never
automatically excluded solely because of age.

### An initial 50/50 daily split

Each weekday (Mon–Fri) targets up to 20 eligible prospects: 10 chosen from
the highest provisional scores (testing what I currently think fits best)
and 10 chosen through stratified exploration (a deliberate spread across
different customer groups, industries, operational profiles, problem
hypotheses and Method7 offers, capped so no single sector or offer dominates
the mix). Both groups face the same evidence, UK data-protection (UK GDPR)
and electronic-marketing (PECR) checks. The split is kept in settings rather
than hard-coded.

The first ranking is provisional. I preserve the selection strategy, the
scoring-model version and (where practical) the selection probabilities so
future results can be judged honestly. Neither the scoring weights nor the
50/50 split change on their own: recommendations wait for enough real
commercial outcomes and need Simon's approval.

### Extensible catalogues, templates and AI models

Method7's capabilities, offers and verified case studies (including HACCP
Compliance, artAML, M7SEO, Moonrakers Judo Club and Roofus) sit in a
checked catalogue. Ideal customer profiles (the types of business Method7
targets) and operational profiles sit beside them; as evidence builds, I may
propose new ones, always marked as proposed until Simon approves them.

Simon's existing software introduction letter is the first approved email
template. Whenever no approved template suits a prospect, I draft a proposed
template and highlight it as awaiting template approval before it can be
sent or reused. Classification, drafting and fact-checking each take their
own AI model and daily call cap from settings so costs stay predictable.

### Resilient queue and human sending boundary

If the eligible pool runs short, a template awaits approval or Simon sets a
draft aside, the daily queue runs short or refills from eligible prospects
without ever relaxing legal or evidence checks. Each queued email moves
through distinct states: ready for review, awaiting template approval,
approved for sending, opened in Mail and confirmed sent. Rejected emails and
rejected prospects go into separate parked queues and never return on their
own. Apple Mail stays the human sending boundary for now, behind a sending
interface that can be swapped later.

All earlier rules still stand: I never invent problems, contact details or
evidence; hypotheses stay clearly marked as unconfirmed; prospect data stays
outside my repository; nothing goes out without Simon's individual approval.

## Consequences

- Trying a new sector, updating an offer or adjusting the 50/50 split
  becomes a reviewed settings change rather than a code rewrite.
- Keeping half of each day's batch for exploration slows short-term focus on
  any one sector, in exchange for honest evidence about which businesses
  want to talk to Method7.
- Six settings files need strict cross-checking so broken links, unapproved
  case studies or relaxed compliance rules cannot slip in. That check now
  lives in `agents/leads/strategy.py` and its offline tests before later
  phases build the database tables, discovery pipeline, daily queue and
  review screens.

Update, 30 November 2026: decision 0079 retires the 50/50 split. The
daily queue now holds only the companies Simon picks on the Found page,
so nothing chooses businesses by score or at random any more. The gates,
catalogues and templates set out here still apply to every email. The
learning report keeps the experiment's past data and says it ended on
30 November 2026.

## Update, 4 December 2026

Some of this has changed since. Once the mail account is set up,
emails go through it instead of Apple Mail, with Mail kept as a
fallback (decision 0066). Approving an email no longer sends it: Simon
approves each one, then sends the approved ones together (decision
0082). On 2 December 2026 the experiment's leftover settings, such as
the working days, the daily 20 and the 10 and 10 split, were taken out
of the settings file (issue #570). The checks a business must pass
before its first email keep their values. The catalogues of Method7's
work, the customer groups and each stage's own model and daily limit
still stand.

## Update, 11 December 2026

I no longer propose templates (issue #770). Every way into the queue
now names an approved template, so drafting a proposed template could
only run for an old item from the retired experiment lane. Simon
retired it with everything around it: the prompt, the review panel for a
proposed template and the "awaiting template approval" state's handling.
An item still waiting for a proposed template, or with no template, is
taken off the queue when the leads page starts, never deleted. Its
company goes back on Found with the reason in its history.
