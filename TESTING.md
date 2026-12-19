# Manual Testing — Kala Living E-Commerce Template

Manual cross-device QA performed by the author on his own live template:
every flow below is checked on a mobile phone and a desktop browser, as both
buyer and seller, before a version is called done. Defects found are logged
in [BUGS.md](BUGS.md). The template is a single static `index.html` with
browser-side simulated accounts, payment, and labels, so testing covers the
simulated flows end to end, including state shared between buyer and seller.

## Scope

- Buyer: homepage, catalog, product detail, cart, vouchers, checkout with
  cascading address, courier and shipping cost, payment states, order
  tracking, reviews, wishlist, account, chat/FAQ, store themes.
- Seller (Seller Centre): login gate, dashboard, product CRUD, stock
  warnings, order processing, shipping labels, transactions/payout, voucher
  management, review replies.
- Cross-cutting: single-session rule between buyer and seller, persistence
  in `localStorage`, responsive layout, price formatting.

Out of scope: real payment gateway, real authentication, live courier
rates — these need a backend and are simulated in the browser.

## Environments

| Environment | Notes |
| --- | --- |
| Mobile phone browser | Bottom navigation, cart drawer, sticky actions, catalog grid |
| Desktop browser | Wide catalog, Seller Centre tables and charts |
| Buyer session | Demo buyer account; guest browsing before login |
| Seller session | Demo seller account; must not coexist with a buyer session |
| Fresh vs returning state | Cleared storage (first visit) and saved cart/orders (returning) |

## Manual test cases

| ID | Area | Steps | Expected result |
| --- | --- | --- | --- |
| TC-01 | Homepage | Load homepage on phone and desktop; scroll all sections | Promo carousel, category shortcuts, Flash Sale countdown, claimable voucher strip, and best sellers render without overlap |
| TC-02 | Catalog | Open catalog; filter by category, price, rating, promo; search; sort; switch grid/list; paginate | Result counts and products update per filter; pagination keeps filters applied |
| TC-03 | Search suggestions | Type a misspelled product name in search | Typo-tolerant suggestions still surface the intended product |
| TC-04 | Product detail | Open a product; switch variants; check stock, weight, specifications, related products | Variant selection updates price/stock; related products link to their own detail pages |
| TC-05 | Cart | Add items, change quantities, remove an item, reopen the cart drawer | Totals recalculate; drawer stays usable on mobile without covering navigation |
| TC-06 | Voucher | Apply each voucher code (KALA10, WELCOME15, HEMAT20, GRATISONGKIR); apply an invalid code | Valid codes discount the correct component (items or shipping); invalid code is rejected with a clear message |
| TC-07 | Checkout address | Fill the address cascade Province → City/Regency → District → Village | Each level filters the next; postal code fills automatically |
| TC-08 | Courier & shipping | Choose couriers (JNE, J&T, SiCepat, AnterAja, express, instant for Jabodetabek) with different destination zones and weights | Shipping cost breakdown updates transparently by zone, weight, courier, and subsidy promo |
| TC-09 | Payment states | Place an order; pay via VA, QRIS, e-wallet, and card paths; let one payment expire | Order shows Awaiting Payment with a deadline; paid orders advance; expired payment is handled without a stuck order |
| TC-10 | Order tracking | Track an order with order code + email before shipping, after shipping, after delivery | Timeline reflects real status; "received" confirmation is only available after the order is shipped |
| TC-11 | Reviews | Submit a review with stars, text, and photo; filter reviews; try editing twice | Review posts; filter works; edit is allowed once within 7 days only |
| TC-12 | Wishlist & account | Save items to wishlist; view order history and saved addresses | Wishlist persists across reload; account pages show the buyer's own data |
| TC-13 | Single-session rule | Log in as buyer, then log in as seller (and the reverse) | Only one session exists at a time; the earlier session is signed out |
| TC-14 | Seller dashboard | Log in to Seller Centre; check KPI summary and 7/30-day sales chart | Figures match completed transactions; low-stock and new-order notifications appear |
| TC-15 | Seller products | Add a product; edit price/stock; deactivate; delete; sort by stock, best-selling, price, name, rating | Changes reflect in the buyer catalog; Out of stock / Low stock badges appear correctly |
| TC-16 | Seller orders | Process a paid order: enter tracking number, print label, ship, mark complete | Buyer tracking updates when the seller ships; label is a printable A6 PDF with Code128 barcode |
| TC-17 | Seller finance | Open completed transactions; check seller funds, payout status; export CSV | Amounts reconcile with orders; CSV downloads with the same figures |
| TC-18 | Seller reviews & vouchers | Reply to and hide a buyer review; create and disable a voucher | Buyer side reflects hidden/replied reviews; voucher works only while active |
| TC-19 | Store themes | Switch Earthy, Fresh, Bold, Minimal themes; reload | Theme applies across pages and persists; product photo areas stay neutral |
| TC-20 | Persistence | Add to cart, place an order, reload the page, reopen the template later | Cart, orders, reviews, and settings survive reload via `localStorage` |

## Cross-device checklist

Run on both phone and desktop after every change:

- [ ] Homepage sections render without overlap; bottom navigation usable on mobile
- [ ] Catalog filters, search, sort, and pagination agree with each other
- [ ] Cart totals, voucher discounts, and shipping breakdown add up
- [ ] Address cascade filters correctly and postal code auto-fills
- [ ] Payment deadline and Awaiting Payment state behave; expiry is handled
- [ ] Buyer tracking mirrors seller shipping actions
- [ ] Single-session rule holds in both login directions
- [ ] Seller label prints as A6 PDF with a scannable-looking Code128 barcode
- [ ] No placeholder text, duplicated sections, or leftover sample wording
- [ ] Prices formatted consistently; toasts do not cover mobile navigation
- [ ] State persists after reload; first-visit state is clean

## How defects are reported

Each defect found during QA is recorded in [BUGS.md](BUGS.md) with:

1. **Title and ID** — one line describing the failure.
2. **Found during** — phone or desktop QA, and the month found.
3. **Steps to reproduce** — the shortest path that triggers it.
4. **Expected vs actual** — what should happen and what happened instead.
5. **Severity** — Blocker (flow unusable), Major (wrong or misleading
   result), Minor (layout/cosmetic), Trivial (wording).
6. **Status and fix verification** — after a fix, the same steps are re-run
   on the live demo on the device where it was found, plus a check of the
   neighbouring flow (for example buyer view after a seller-side fix).
