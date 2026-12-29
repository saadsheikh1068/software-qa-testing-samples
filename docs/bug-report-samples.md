# Bug Report Samples — ShopNest (Fictional App)

## BUG-01 — Checkout total ignores discount code — Severity: Critical
- **Environment:** Staging build 1.4.2, Chrome desktop
- **Steps:** Add any item > apply valid code WELCOME10 at cart (discount shows) > proceed to checkout.
- **Expected:** Checkout total includes the 10% discount.
- **Actual:** Checkout total returns to full price; discount line disappears.
- **Impact:** Customers overcharged vs quoted price; trust and refund risk.
- **Evidence:** Screenshots of cart vs checkout totals attached in a real report.

## BUG-02 — Reset link still works after password change — Severity: High
- **Steps:** Request reset link > reset password > open the same link again.
- **Expected:** Link rejected as already used.
- **Actual:** Link opens the reset form again.
- **Impact:** Account-takeover risk if the link leaks.

## BUG-03 — Cart badge does not update on mobile Safari — Severity: Medium
- **Steps:** iOS Safari, add item from product page.
- **Expected:** Badge increments immediately. **Actual:** Badge updates only after page reload.

## BUG-04 — Price sort high-to-low returns ascending order — Severity: Medium
- **Steps:** Catalogue > sort Price: High to Low. **Actual:** Cheapest first (same as Low to High).

## BUG-05 — Footer shows previous year — Severity: Low
- Cosmetic; fix with next content update.

Severity guide: Critical = blocks purchase/data loss/security; High = major feature broken, workaround painful; Medium = feature impaired, workaround exists; Low = cosmetic.
