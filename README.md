# Ijarah and Ijarah Muntahia Bittamleek (IMB) Management on ERPNext

**Showcase.** A working lease book for a leasing company, built on ERPNext (Frappe v16). The company buys equipment
and leases it to businesses for a fixed monthly rental, either as a plain Ijarah (the company keeps the asset) or as an
Ijarah Muntahia Bittamleek (ownership passes to the customer at the end, as a gift or by sale at a stated price).
Every entry is a real, balanced debit and credit in the ERPNext ledger.

The client is fictional: **Barakah Leasing Company Limited**, with 12 contracts (6 plain Ijarah and 6 IMB).
The figures below come from the project's calculation engine and were proved against the ERPNext ledger to the cent.

## What the client gets

| Part | What it gives the client |
|---|---|
| Ijarah Contract document | Asset, cost, term, rental, deposit, start date and, for IMB, how ownership passes |
| Schedule | Rental and depreciation for every month, produced by the system and exact to the cent |
| Automatic posting | Every journal entry is posted by the system, with a daily job; cancelling a contract reverses every entry |
| Monthly report | Rentals due and received, rental income, depreciation, accumulated depreciation, net book value and deposit held, per contract and in total, for any month |
| Home page | Count cards, three charts and shortcuts, including the Chart of Accounts |
| Proof | A check that the ERPNext ledger equals the engine for the whole life of every lease |

## The journal entries

| Moment | Debit | Credit |
|---|---|---|
| Lease starts: asset bought | Ijarah asset (cost) | Cash |
| Lease starts: deposit received | Cash | Security deposits held |
| Each month: rental earned | Rental receivable | Rental income |
| Each month: rental received | Cash | Rental receivable |
| Each month: depreciation | Depreciation expense | Accumulated depreciation |
| Lease ends: deposit returned | Security deposits held | Cash |
| IMB ends, gift | Accumulated depreciation | Ijarah asset (cost) |
| IMB ends, sale | Cash (price), Accumulated depreciation | Ijarah asset (cost) |

An entry that does not balance cannot be created. For a plain Ijarah the asset stays on the books after the lease.

**Worked example, contract IJ-005 (an IMB sold at the end).** Cost 2,900,000; end value and sale price 145,000; 30 months.
It depreciates 2,755,000 over the lease, which is 91,833.33 a month. At the end the sale entry is
Dr Cash 145,000, Dr Accumulated depreciation 2,755,000, Cr Ijarah asset 2,900,000. There is no gain or loss on the transfer.

## Depreciation basis

Each contract carries one basis, chosen by the company with its Shariah adviser and auditor.

| Basis | Meaning |
|---|---|
| USEFUL_LIFE (plain Ijarah, default) | The whole cost is depreciated over the asset's useful life; the asset is still on the books when the lease ends |
| LEASE_TERM (always for IMB) | Cost less end value is depreciated over the lease, so the asset reaches its end value exactly when ownership passes |

## Headline figures

| | |
|---|---|
| Contracts | 12 (6 plain Ijarah; 6 IMB: 3 gift, 3 sale) |
| Total asset cost | PKR 62,400,000.00 |
| Total rentals over all the leases | PKR 77,427,000.00 |
| Total depreciation over all the leases | PKR 43,103,142.80 |
| Security deposits received | PKR 4,190,000.00 |
| Monthly schedule rows | 468 (last rental due 15 June 2031) |
| Journal entries over the life of the book | 1446 |

Ledger after every lease has ended:

| Account | Balance (PKR) | Side |
|---|---|---|
| Cash | 15,491,000.00 | Debit |
| Ijarah asset | 30,500,000.00 | Debit |
| Accumulated depreciation | 11,667,142.80 | Credit |
| Rental receivable | 0.00 | Nil |
| Security deposits held | 0.00 | Nil |
| Rental income | 77,427,000.00 | Credit |
| Depreciation expense | 43,103,142.80 | Debit |

The rental receivable and the security deposits held end at exactly 0.00. The IMB assets leave the books at transfer.
The plain Ijarah assets remain at cost less depreciation, PKR 18,832,857.20.

## Screens

**Home page: count cards, charts and shortcuts**

![Home page: count cards, charts and shortcuts](screenshots/01_home_page.png)

**The Ijarah Contract list**

![The Ijarah Contract list](screenshots/02_contract_list.png)

**One contract: terms and schedule table**

![One contract: terms and schedule table](screenshots/03_contract_form.png)

**A journal entry: rental received, debit Cash and credit Rental receivable**

![A journal entry: rental received, debit Cash and credit Rental receivable](screenshots/04_start_entries.png)

**The monthly report**

![The monthly report](screenshots/05_monthly_report.png)

## In this repository

| File | What it is |
|---|---|
| `CLIENT_BRIEF.md` | What the client asked for |
| `DEMO_SCRIPT.md` | A ten-minute walk-through of the screens |
| `screenshots/` | The screens of the finished system |

## What is not published

The calculation engine, the ERPNext app and the tests are not published here. The full source and the sealed handover
pack are delivered in a paid engagement.

## Limits

- Late-payment charges, early termination, impairment, sub-leases, variable rentals and major-maintenance claims are out of scope.
- The depreciation basis, the rental due-date convention and the treatment of the security deposit as a liability returned
  in cash are policy choices. They need confirmation by a Shariah adviser and the company's auditor before real use.
- This is a portfolio build for a fictional client. It has not been audited. The licensed text of the AAOIFI standards was
  not reproduced.

## Rights

All rights reserved. See `LICENSE`. Enquiries: through my LinkedIn profile, linked on my GitHub profile.
