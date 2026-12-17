# Phone transfer tools — published licence terms and route coverage

A structured record of what **13 phone transfer products** publish about their own licensing, refunds, trials and transfer-direction coverage. Every value was read from the vendor's own store or product page, not from resellers, coupon sites or affiliate feeds.

The point of this repository is narrow: when you compare these tools, the numbers that decide whether a purchase is *reversible* are not on any comparison page, and they are usually not on the vendor's page either. So they are written down here, with the date each one was read and the URL it was read from.

- `data/tools.csv` — one row per product: rank, score, platforms, setup model, price summary, licence seats, permanent licence price, refund window, trial behaviour, WhatsApp support, source URL, date checked.
- `data/route-coverage.csv` — one row per product per direction (52 rows): what the vendor documents for Android→Android, Android→iPhone, iPhone→Android, iPhone→iPhone.

A rendered, prose version of the same data lives at [phone-to-phone.com/best-phone-transfer-tools/specs](https://www.phone-to-phone.com/best-phone-transfer-tools/specs/).

---

## Licence terms

| # | Product | Score | Licence seats | Permanent licence | Refund window | Trial behaviour | Source checked |
|---:|---|---:|---|---|---|---|---|
| 1 | Coolmuster Mobile Transfer | 9.1 | 1 PC | $35.95 | 30 days | Capped | 2026-11-10 |
| 2 | Wondershare MobileTrans | 8.7 | 5 phones | $39.95 | 7 days | Capped | 2026-11-10 |
| 3 | iReaShare Phone Transfer | 8.4 | 1 PC | $39.95 | 30 days | Not documented | 2026-11-10 |
| 4 | MobiKin Transfer for Mobile | 8.3 | 1 PC | None (annual) | Not published | Not documented | 2026-11-10 |
| 5 | Wondershare Dr.Fone – Phone Transfer | 8.1 | 1-5 devices | $115.95 (Mac) | 7 days | Capped per module | 2026-11-10 |
| 6 | Aiseesoft MobieSync | 8.0 | 1 PC (3 PCs $79.96) | $49.96 | 30 days | Not documented | 2026-11-10 |
| 7 | iMobie AnyTrans | 7.8 | 1 device + 1 PC | None (monthly) | Not published | Capped | 2026-11-11 |
| 8 | Tenorshare iCareFone | 7.6 | 1 PC, 5 devices | $59.95 | 7 days | Partial check | 2026-11-10 |
| 9 | EaseUS MobiMover | 7.2 | 3 computers | $69.95 | Not published | Capped | 2026-11-11 |
| 10 | Jihosoft Phone Transfer | 6.9 | 1 PC, Windows only | $29 | Not published | None | 2026-11-11 |
| 11 | ApowerTrans | 6.4 | Not stated | $59.99 | Not published | Not documented | 2026-11-11 |
| 12 | Aiseesoft FoneCopy | 6.2 | 1 PC (multi-user $79) | $49 | Not published | Sign-up required | 2026-11-11 |
| 13 | Syncios Data Transfer | 5.0 | 1 PC | $29.95 | Not published | None (paid only) | 2026-11-11 |

## Documented route coverage

| Product | Android → Android | Android → iPhone | iPhone → Android | iPhone → iPhone |
|---|---|---|---|---|
| Coolmuster Mobile Transfer | Full | Contacts + books | Full, no apps | Contacts + calendars |
| Wondershare MobileTrans | Full | Full | Full | Full |
| iReaShare Phone Transfer | Full | Full | Full | Full |
| MobiKin Transfer for Mobile | Full | Full | Full | Full |
| Wondershare Dr.Fone – Phone Transfer | Full | Full | Full | Full |
| Aiseesoft MobieSync | Full | Contacts + media | Full | Contacts + media |
| iMobie AnyTrans | No | No | Partial | Full |
| Tenorshare iCareFone | No | No | No | Full iOS management |
| EaseUS MobiMover | No | No | Partial | Full |
| Jihosoft Phone Transfer | Full | Partial | Partial | Partial |
| ApowerTrans | Documented | Documented | Documented | Documented |
| Aiseesoft FoneCopy | Partial | Partial | Partial | Partial |
| Syncios Data Transfer | Full (Ultimate) | Partial (Ultimate) | Partial (Ultimate) | Partial (Ultimate) |

---

## What the data shows

**Seven of thirteen publish no refund window.** MobileTrans and iCareFone state 7 days; Coolmuster, iReaShare and MobieSync state 30; the remaining seven — MobiKin, AnyTrans, MobiMover, Jihosoft, ApowerTrans, FoneCopy and Syncios — have no refund term on the product page fetched. This is a documentation gap, not proof that refunds are refused. It does mean that on those seven the money leaves before you learn whether the tool reads your phone.

**Ten of thirteen sell a permanent licence under $70**, in a band from $29 to $69.95 with a median around $49. Dr.Fone is the outlier at $115.95 for the Mac toolkit. Two sell no permanent licence at all: MobiKin's is a one-year licence that auto-renews, AnyTrans is subscription-only.

**Eight of thirteen licence one computer or one phone.** Only MobileTrans (five phones), MobiMover (three computers) and iCareFone (five mobile devices) scale without a second purchase. ApowerTrans publishes no seat count and Dr.Fone's varies by tier, so they are not counted in the eight.

**Four of thirteen document full coverage on all four directions:** MobileTrans, iReaShare, MobiKin and Dr.Fone. On the other nine, at least one direction has a category missing in the vendor's own documentation.

**A trial is not a trial run.** Six ship a capped trial — enough to confirm the tool detects your phone, not enough to finish a migration. One gates the trial behind registration, two ship as paid downloads with no trial, and four do not describe trial behaviour at all.

---

## Vocabulary

The values above are deliberately limited. Anything the vendor page did not state is recorded as a gap rather than inferred.

**Route coverage**

| Value | Meaning |
|---|---|
| `Full` | Vendor documentation states all categories in that direction are covered by this product's own licence |
| `Partial` | Some categories covered; the vendor names which |
| `No` | Vendor documentation does not list the direction as supported |
| `Documented` | Vendor claims the direction but gives no category-level detail that could be verified |
| `(Ultimate)` | Coverage requires a licence tier above the entry price |
| e.g. `Contacts + books` | The vendor's own category list, quoted rather than normalised |

**Trial behaviour**

| Value | Meaning |
|---|---|
| `Capped` | Trial build limits the number of items per category |
| `Capped per module` | The cap applies inside each separately-priced module |
| `Partial check` | Trial confirms some but not all preconditions |
| `Sign-up required` | Trial gated behind registration |
| `None` | No trial build published |
| `Not documented` | The product page does not describe trial behaviour |

**Refund window**

| Value | Meaning |
|---|---|
| `N days` | Explicit window on the fetched page |
| `Not published` | No refund term on the fetched page — *not* the same as "no refunds" |

---

## What this dataset is not

It is a record of **published claims**, not measurements. No tool in this table was run against a device to produce these values, and nothing here should be read as a statement about actual behaviour.

Not covered, and not claimable from documentation:

- transfer speed, or time to move a given data volume
- success rate on any specific phone, OS version or carrier
- data integrity after a transfer
- whether a documented route works in practice
- support responsiveness, or whether an unpublished refund policy exists

Scores in the table come from the editorial ranking on the source site and are included only so the licence facts can be read against it. They are opinion; the licence and route columns are transcriptions.

## Method

- Each value was read from the vendor's own product or store page in a normal browser session, on the date in the `source_checked` column.
- Prices are USD list prices as displayed, excluding VAT. Regional pricing, promotions and bundle tiers differ and are not normalised.
- Where a page blocked automated clients, the value came from a browser session and is marked with the same date as everything else. No value is sourced from a cached third-party page.
- Where a vendor names a higher tier for a capability, the tier is recorded in the value rather than folded into a bare `Full`.

## Corrections

Prices and terms in this category change often. If any value here is stale, **open an issue with the URL and the date you read it** — that is more useful than a pull request, because the correction needs a new `source_checked` date.

Corrections that change a counted claim (the "seven of thirteen", "ten of thirteen", "eight of thirteen", "four of thirteen" figures above) will be applied to this README and to the source page together, so the two do not drift apart.

## Licence

This dataset is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Full text: <https://creativecommons.org/licenses/by/4.0/legalcode>.

Attribution: link to this repository. The prose rendering and the ranking are separately maintained at [phone-to-phone.com](https://www.phone-to-phone.com/best-phone-transfer-tools/specs/).
