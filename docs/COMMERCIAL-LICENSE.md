# Gryvia Apple Business-Use License (draft for review by Zyvor AI Labs Private Limited and its counsel)

> **Free, with no order** ([Free Use Addendum](https://github.com/zyvorai/gryvia-apple/blob/main/FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes for your own internal operations, production included. Where this page says a paid order or licence is needed, it means use beyond these grants.

Gryvia Apple is source-available under the Business Source License 1.1 (`LICENSE`: its Additional Use Grant no longer allows free personal use for versions after v0.4.0). This page describes the paid
grants: a **Personal** plan for one individual and **business and commercial** plans.

## Personal plan

Personal means one individual, for no business, employer or income-producing purpose. It is a one-time payment of
INR 4,299 including GST in India (about US$43 excluding tax elsewhere), covers that individual's own Macs, and is the lowest-priced plan. It does not
cover business use; use a plan below for that.

## The business grant

On receipt of payment for a business plan below, Zyvor AI Labs Private
Limited ("Licensor") grants the payer ("Licensee", an individual or a single legal entity) a perpetual, worldwide,
non-exclusive, non-transferable licence to:

1. use Gryvia Apple in business and for commercial purposes, on machines the Licensee owns or operates;
2. do so for the version bought and every later version released under the BUSL by Licensor during the paid year;
3. modify the source for the Licensee's own use.

## Plans (INR includes 18% GST in India; US dollar prices exclude tax and apply outside India)

Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees); or request a US-dollar invoice by bank transfer. Custom pricing: contact sales@zyvor.dev. [Buy](https://zyvor.dev/buy#gryvia); free 30-day trial key from sales@zyvor.dev.

| Plan | Price | Covers |
|---|---|---|
| Personal | INR 4,299 one-time (about US$43 excl. tax outside India) | One individual, no business use |
| Solo / small team | INR 4,999 per year (about US$50 excl. tax outside India) | One legal entity, up to 5 Macs |
| Team | INR 19,999 per year (about US$202 excl. tax outside India) | One legal entity, up to 25 Macs |
| Larger fleets | by quote | More than 25 Macs or several entities: sales@zyvor.dev |

Payment is by invoice. *[Licensor and counsel to confirm: the grant text above says "perpetual" and these plans are annual, so decide whether the grant is perpetual for the versions released while paid, or lapses.]*

## What it does not cover

- Redistribution, sublicensing, reselling, or hosting Gryvia Apple as a product or service for third parties.
- Removing licence notices (`LICENSE`, SPDX headers).
- More than one legal entity: affiliates and customers need their own grant.
- Any promise about GPU runtime performance. MLX, llama.cpp and other runtimes are configured by the Licensee;
  `TEST_RESULTS.md` lists what was and was not measured.

## Proof and terms

- The invoice or payment receipt is the proof. Earlier purchasers need no key. The Mac app can show an optional licence key (for example the free 30-day trial key from sales@zyvor.dev); it never disables features and makes no network calls.
- Provided as is, no warranty, under the same disclaimers as the BUSL. Payments are non-refundable except as
  required by law.
- Questions, receipts, new download links, and larger or multi-entity licences: sales@zyvor.dev.
- Governing law and venue: *[Licensor and counsel to fill in]*. Tax and GST treatment: *[Licensor and counsel to fill in]*.

## Open questions for counsel

- `LICENSE` now has no free personal-use grant for versions after v0.4.0, while v0.4.0 and earlier keep the grant they were published under (it cannot be withdrawn). Counsel to confirm the wording, in particular that BUSL 1.1 still lets anyone copy, modify and make **non-production** use of the source without paying, and how "production" is told apart from personal evaluation.
- Whether the INR 420 and INR 4,299 one-time grants sold earlier stays perpetual for those payers, and how the annual plans relate to it.
- Whether the Mac-count limits (5 and 25) are the right lines, and how "a Mac" is counted for machines that are rebuilt or shared.
- The exact line between personal and business use for freelancers and employees using Gryvia Apple at work.
- Transferability on a company sale, and what happens to prior payers if terms change.
