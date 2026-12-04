---
title: Method7's online shop work becomes case studies
date: 2026-11-23
status: accepted
tags: [agents, leads, sales]
summary: My leads agent can now point product brands that sell online to two pieces of Method7's own online shop work. Emails call Method7's own smokehouse "our own", never a client's.
draft: false
---

## In plain English

When my leads agent writes to a product brand that sells online, it
used to have no shop work to point to, so its emails stayed general.
Now it has two case studies: an online supplement shop Method7 built
and the online shop for Vii Dohtem, Method7's own smokehouse business.
A case study is a write-up of one piece of past work. The smokehouse is
Method7's own, so its emails say "our own smokehouse", never a client's.

## Context

Decision 0045 added a customer group for product brands that sell their
own products through an online shop on their own website. Decision 0044
lets an email name an example of past work only when a case study
matches the business's group closely, the "excellent" tier. No case
study matched the new group, so every email to it got the general tier.
None of its three offers was about shops either.

Simon gave these facts in chat on 23 November 2026:

1. Method7 built an online vitamin and supplement shop on WordPress and
   WooCommerce in 2020–2021, which is still live. Simon said emails
   must not name it, because the name might distract readers. Simon
   also said it taught Method7 a lot about WordPress, its plugins
   (add-ons) and their well-known problems.
2. Vii Dohtem is Method7's own company. Its smokehouse in Wiltshire
   makes smoked fish, cheese and pâté. One WooCommerce shop is the
   engine behind three websites: the shop, viidohtem.co.uk and Cutting
   Edge, a knife sharpening service. The shop is built and ready to
   trade but is not selling yet.
3. The smokehouse in the existing food-safety case study is Vii Dohtem,
   so that is Method7's own work, not a client's.
4. Both new case studies are excellent for product brands selling
   online. The Vii Dohtem shop is also excellent for food and drink
   makers.

The existing food-safety summary said it was "built for a smokehouse",
which reads as a client's job. My example sentences for Claude said the
same.

## Options

1. **Leave the new group on the general tier** until a client's online
   shop can be written up. Safe, but it leaves real work unused.
2. **Add the two pieces of work as case studies**, with rules so emails
   never present Method7's own work as a client's and never claim the
   Vii Dohtem shop sells.

## Decision

Issue #337 sets out option 2 and one of my agents built it.

**Two case studies.** `online_supplement_shop` is named only "Online
supplement shop", with the sector "Online retail" and a link to
method7.co.uk/services. Its summary lists what the code shows, such as
Stripe card payments, stock management, product bundles and
back-in-stock alerts. It never names the shop or its address. Its note
on where the facts came from names the code, but that note is never
given to Claude. `vii_dohtem_shop` says plainly that it is Method7's own
smokehouse business and that the shop is built and ready to trade but
is not selling yet. It links to shop.viidohtem.co.uk. It and the
food-safety case study both say they were for the business
`vii_dohtem`.

**The matches.** Following Simon's fact 4:

| Case study | Excellent for |
| --- | --- |
| Online supplement shop | product brands selling online |
| Vii Dohtem shop | product brands selling online; food and drink makers |

The food-safety case study keeps its matches. Its summary now says it
was built for Vii Dohtem, Method7's own smokehouse business, not a
client's.

**An online shop offer.** A new offer, `online_shops`, is a free first
conversation about building an online shop, or sorting out an existing
one, so that it is quick to run and does not depend on a pile of
plugins. It points to both new case studies and comes first in the
product brands group's offers. No other group's offers change.

**Rules for Claude.** Both of Claude's queue drafting instructions now
say: when a case study is Method7's own business, call it "our own";
never present it as a client's work; and name no business beyond a
case study's name. The example sentences now say "our own smokehouse".
The fact check lists any sentence that calls Method7's own work a
client's, says the Vii Dohtem shop sells, takes orders or has customers,
or names a business that is not a case study's name.

**Tests.** A test checks that nothing about a case study given to Claude
names the supplement shop, in any capitals. Others check the matches,
the rules in each set of instructions and that no new summary claims
sales, customers, orders or results.

## Consequences

- Emails to product brands can now name one piece of shop work, which
  should make them more specific.
- Food and drink makers now get two case studies instead of one, but
  both are work for the same business, Vii Dohtem. A case study can now
  say which business it was for. The word check for past work in
  the plural (decision 0044) counts businesses, not case studies. So it
  still fails "I've built systems for food producers" in an email to a
  food maker. Product brands get work for two businesses, so a plural
  such as "online shops" may pass there.
- Every food and drink maker is shown the Vii Dohtem shop, even one with
  no shop of its own. Choosing case studies for each business, such as
  showing the shop only to food makers that sell online, is an idea for
  later.
- When the Vii Dohtem shop starts selling, its summary and the fact
  check rule need changing.
- Drafts already in the queue were written before this. They change
  only when they are drafted again.

Simon accepted this when the pull request for issue #620 merged.
