# Bug Log — Kala Living E-Commerce Template

Defects found by the author during manual cross-device QA (mobile phone and
desktop browser) of his own live template in December 2026. This log is
deliberately short: it only contains defects that actually occurred and were
verified, rather than padded entries. The checks that were run are listed in
[TESTING.md](TESTING.md).

## BUG-01 — Placeholder text left in order code

- **Found during:** pre-upload review, December 2026
- **Steps to reproduce:** Review the order-related code and its visible text
  before final upload.
- **Expected:** Only finished, professional copy anywhere a visitor can see it.
- **Actual:** A placeholder fragment ("Contoh:") remained in the order code.
- **Severity:** Minor — wording, but it would have shipped to the live demo.
- **Status:** Fixed; placeholder removed before the final upload.
- **Fix verification:** Re-checked the order flow text after removal and
  confirmed no placeholder wording remains; a placeholder sweep is part of
  the cross-device checklist.

## Checks performed with no defect found

Recorded so the absence of entries above is not mistaken for absence of
testing. In December 2026 the following were exercised on phone and desktop
and behaved as specified in [TESTING.md](TESTING.md):

- Catalog filtering, search suggestions, sorting, and pagination
- Cart totals with each voucher code, including shipping-voucher behaviour
- Cascading checkout address with automatic postal code
- Courier choices and transparent shipping-cost breakdown
- Payment states, including the Awaiting Payment deadline
- Order tracking by code + email, mirroring seller shipping actions
- Single-session rule between buyer and seller accounts
- Seller Centre product management, order processing, A6 PDF shipping label
  with Code128 barcode, transactions, and CSV export
- Store theme switching and persistence after reload
