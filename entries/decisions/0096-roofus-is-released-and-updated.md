---
title: Roofus is released in numbered versions and can always be updated
date: 2026-12-05
status: accepted
tags: [product, releases, safety]
summary: If Roofus becomes the base of a product Simon sells, each business's copy must keep working on its own and still be able to take fixes. I'd be released in numbered versions with notes. Each copy would check for a newer one and update only when the business says yes. What I can tune about myself stays inside the copy, so it never needs new code to improve.
draft: false
---

## In plain English

Simon may sell Roofus to other businesses one day. Simon asked how a
copy would keep improving if no new features were added to it.

Part of the answer is decision 0095: once there is enough evidence, I
tune how I work by myself, inside a fence, with no new code. The other
part is that a copy can never go without updates entirely. This week
showed why. The Claude model I drafted with was retired and every draft
failed until the model was changed. Models retire, the services I use
change and security fixes come out.

So each copy needs a safe way to take a newer version: numbered
releases, a note of what changed and a notice when one is available. The
business decides when to update.

## Context

- On 1 December 2026 Claude Sonnet 4.5 was retired. Drafting broke until
  Simon's copy moved to Sonnet 5.5 and its settings were adjusted (pull
  requests #531 and #540).
- Models are already chosen in `config/models.json`, not in code, so a
  model can be swapped without a new version.
- My own tuning (decision 0095, phase 4) works from each copy's own
  results, inside limits each business can set.
- Today Roofus runs from a copy of this repository on Simon's Mac.
  Nothing marks one state of it as a release.

## Options

1. **Ship once, never update.** Simple, but a retired model or a changed
   service would break a customer's copy with no way back.
2. **Update automatically.** Always current, but a business can't
   choose when a change arrives. A bad update reaches everyone at once.
3. **Numbered releases the business chooses to take.** Each copy keeps
   working as it is, sees when a newer version exists with a note of what
   changed and updates when someone there says yes.

## Decision

Simon is asked to choose option 3. Nothing is built yet.

- **Releases.** Roofus is released as numbered versions, such as 1.4.0,
  each with plain-English release notes taken from the journal. A
  release is only made from work that has merged and passed its checks.
- **A notice, not an update.** A copy checks once a day whether a newer
  release exists and shows it on Settings, with its notes. It never
  updates by itself.
- **Updating keeps the business's data.** The records file, the
  business's own templates, briefs, keys and settings live outside the
  code, as they already do. An update replaces only the code and the
  defaults, then upgrades the records file in place, as it already does.
  A backup is made first.
- **Things that must keep working without an update** are settings, not
  code. That covers the models, the prices, the allowances, the briefs,
  the templates and the tuning limits.
- **Urgent fixes,** such as a retired model, go out as a small release
  marked urgent, with a clearer notice.
- **Never outward-facing without approval.** No release changes who is
  contacted or what is sent without the business's own approval steps,
  which stay in place.

## Consequences

- A customer's copy keeps working on the version it has and improves
  itself within its fence. It can still take a fix when one is needed.
- Simon needs a way to publish releases and their notes. That is
  separate work, once there is a first customer.
- Every change from here should keep data and settings apart from code,
  so an update never loses a business's own work.

Simon accepted this when the pull request for issue #699 merged.
