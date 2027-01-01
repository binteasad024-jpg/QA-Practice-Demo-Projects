# Bug triage exercise: Kettle & Co. incoming reports

You are the QA owner for the Kettle & Co. shop. Ten reports came in this week from testers, support, and a customer. Some are good, some are vague, some are duplicates, and some may not be bugs at all. Triage them before tomorrow's developer stand-up.

You may open `kettle-and-co.html` and `requirements-for-intern.md` to verify reports. Time limit: 60 minutes.

Severity scale: Critical (data loss, money loss, or app unusable), High (major feature broken, no workaround), Medium (feature works but wrongly, workaround exists), Low (cosmetic or minor).
Priority scale: P1 (fix now), P2 (this sprint), P3 (backlog).

---

## The reports

**BUG-101** | Reported by: Mike (support) | Reporter severity: Critical
Title: Search is broken
Description: customers are complaining the search doesnt work. please fix asap

**BUG-102** | Reported by: Dana (tester) | Reporter severity: Critical
Title: CART TOTAL WRONG!!!
Description: added some stuff to cart and the shipping was charged but should be free. totally wrong. blocker.

**BUG-103** | Reported by: Priya (customer, via support form) | Reporter severity: High
Title: cant log in
Description: i tried to log in a few times and now it says my account is locked. i want to buy tea. very annoyed.

**BUG-104** | Reported by: Sam (tester) | Reporter severity: Medium
Title: Shipping fee charged on a $50.00 cart
Description: 1. Open shop. 2. Add Tea Sampler Box twice (cart subtotal $50.00). 3. Open cart. Expected: shipping shows "Free" per FR-03.5. Actual: $5.99 shipping is added. Chrome 126, Windows 11.

**BUG-105** | Reported by: Lee (tester) | Reporter severity: Low
Title: Promo code
Description: Added a Matcha to the cart, typed SAVE10 and clicked Apply three times. Discount line shows 30% off the subtotal instead of 10%. Seen on Firefox.

**BUG-106** | Reported by: Mike (support) | Reporter severity: High
Title: Site looks bad on phone
Description: my cousin said the site looks weird on his phone. can we make it look better?

**BUG-107** | Reported by: Dana (tester) | Reporter severity: Low
Title: Qty field
Description: in the cart you can type any number in the quantity box. I put 50 and it let me. the + button stops at 10 though.

**BUG-108** | Reported by: Sam (tester) | Reporter severity: High
Title: Sorting by price is wrong
Description: Select "Price: low to high" on the shop page. The cheapest item is not first. Order looks like $11.00, $14.50, $24.00, $25.00, $38.00, $6.00, $7.50, $8.50, $9.00.

**BUG-109** | Reported by: Lee (tester) | Reporter severity: Low
Title: Email validation
Description: At checkout I entered "test@abc" as my email and the order went through. Should have been rejected, I think.

**BUG-110** | Reported by: Priya (customer, via support form) | Reporter severity: High
Title: No confirmation email
Description: I placed an order yesterday and never got an email confirmation. Where is it?

---

## What to deliver

1. **Triage table.** For all 10 reports, give: decision (Valid bug / Duplicate of BUG-xxx / Not a bug / Needs more info / Enhancement or missing requirement), your severity, your priority (P1 to P3), and one line of justification. Say where you disagree with the reporter's severity.
2. **Rewrites.** Pick the 3 weakest reports that are worth keeping and rewrite them as proper bug reports (title, steps, expected vs actual, environment, severity). Where you can't rewrite one, write the exact questions you would ask the reporter.
3. **Stand-up order.** List the top 3 reports you would ask developers to fix first, in order, with one sentence on why.
4. **Process note (2 to 3 sentences).** What would you change in how bugs are reported so that fewer vague reports come in?
