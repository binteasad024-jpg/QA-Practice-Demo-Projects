# Kettle & Co. – Requirements (give this to the intern)

Open `kettle-and-co.html` in any browser. Test account: `qa_intern` / `Test@1234`.
Everything resets on page refresh. Reference these IDs in your test cases for traceability.

## FR-01 Login
- FR-01.1 Username and password are both required; an empty field shows "Enter your username." / "Enter your password."
- FR-01.2 Password must be at least 8 characters, otherwise show a validation message.
- FR-01.3 Wrong credentials show "Username or password is incorrect."
- FR-01.4 After 3 failed attempts the account is locked, even if the correct password is entered afterwards.
- FR-01.5 After a successful login the username is shown in the header and the button changes to "Log out".
- FR-01.6 Logging out returns the user to the shop and clears the signed-in state.

## FR-02 Search, filter and sort
- FR-02.1 Search matches product names, case-insensitively.
- FR-02.2 If nothing matches, show "No products match "<term>"."
- FR-02.3 The category filter shows only products in the chosen category.
- FR-02.4 Search and category filter work together.
- FR-02.5 Sort by price low to high and high to low must order by numeric price.

## FR-03 Cart
- FR-03.1 "Add to cart" adds one unit; adding again increases the quantity. Max quantity per item is 10.
- FR-03.2 Quantity can be changed with the +/- buttons or by typing. Valid range is 1 to 10.
- FR-03.3 Remove deletes the item; an empty cart shows an empty-state message.
- FR-03.4 Cart count in the header always matches the total number of units.
- FR-03.5 Shipping is $5.99, or free when the subtotal is $50.00 or more.
- FR-03.6 Tax is 8% of the subtotal after discount.
- FR-03.7 Promo code SAVE10 gives 10% off the subtotal. It can be used once per order; entering it again shows "Promo already applied." Invalid codes show "Promo code not recognised."

## FR-04 Checkout
- FR-04.1 Checkout requires login. A logged-out user is sent to Login, then to Checkout.
- FR-04.2 Required fields: full name, email, card number, expiry, ZIP.
- FR-04.3 Email must be a valid address (name@domain.tld).
- FR-04.4 Card number must be exactly 16 digits (spaces allowed).
- FR-04.5 Expiry must be MM/YY and not in the past.
- FR-04.6 ZIP must be exactly 5 digits.
- FR-04.7 On success an order number (KC-######) is shown and the cart is emptied.
