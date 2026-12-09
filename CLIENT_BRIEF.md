# Client brief: Barakah Leasing Company Limited (fictional)

## The client

Barakah Leasing is a Shariah-compliant leasing company in Karachi. It buys machinery and
equipment and leases it to small and medium businesses for a fixed monthly rental (Ijarah).
For some customers the lease ends with the customer becoming the owner (Ijarah Muntahia
Bittamleek, IMB). It has 12 live contracts, 6 plain Ijarah and 6 IMB, and manages them in
spreadsheets.

## What the client asks for

1. An Ijarah contract record: the asset and its cost, lease term, monthly rental, security
   deposit, start date, and for IMB how ownership passes at the end (gift, or sale at a
   stated price). The rental is fixed at signing.
2. A rental schedule produced by the system, not typed by hand.
3. An asset register: the leased asset kept on the company's books at cost less depreciation,
   with depreciation worked out by the system.
4. Journal entries posted automatically: asset purchase, security deposit, rental earned,
   rental received, depreciation, and the transfer of ownership at the end of an IMB.
5. A monthly report: rentals due and received, rental income, depreciation and the net book
   value of each leased asset.

## What the client does not ask for

- Late-payment charges. Any such amount is handled outside the books as charity, not income.
  This is recorded as a scope decision, to be checked with the Shariah adviser.
- Early termination, impairment, sub-leases, variable rentals and major-maintenance claims.
  These are listed for a later stage.

## Points to confirm with the Shariah adviser and the auditor

- The lessor keeps the ownership risks and costs during the lease (major maintenance and
  insurance or Takaful on the asset).
- For IMB, the transfer of ownership is a separate arrangement from the lease (a gift, or a
  sale at a stated price), not a condition of the lease contract.
- The security deposit is held as a liability and is not income.
- How depreciation and the asset's end-of-lease value are treated.

## Standards

AAOIFI FAS 32 (Ijarah) for the accounting and AAOIFI Shariah Standard 9 (Ijarah and Ijarah
Muntahia Bittamleek) for the Shariah rules. The wording of the standards is checked against
their source before delivery; no paragraph is quoted from memory.

## Files received

- `data/input/contracts.csv`: 12 contracts, as held in the client's spreadsheet.

## Addendum (Stage 2)

- The depreciation basis is a setting on each contract (USEFUL_LIFE or LEASE_TERM). The default and the reasons are in
  `docs/PRE_BUILD_DECLARATION.md`, section 3.
- The client's spreadsheet gains one column, `depreciation_basis`, filled in by the project.
- Rental timing, deposit treatment and the transfer entries are written out in the declaration and are to be confirmed by
  the Shariah adviser and the auditor.
