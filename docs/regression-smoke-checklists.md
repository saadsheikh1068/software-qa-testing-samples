# Smoke & Regression Checklists (Sample)

## Smoke suite (~15 minutes, every staging deploy)
- [ ] Login with valid account; logout
- [ ] Search a known product; open product page
- [ ] Add to cart; badge and totals correct
- [ ] Checkout happy path with test payment; confirmation shown
- [ ] Order appears in account history
- [ ] Mobile viewport: menu, cart, checkout button reachable

## Regression (before each release)
- [ ] All Critical/High test cases re-run
- [ ] Every fixed bug verified on the new build
- [ ] Neighbouring cases around each fix re-run
- [ ] Discount, sort and filter combinations spot-checked
- [ ] Summary report updated: counts, open bugs by severity, uncovered areas
