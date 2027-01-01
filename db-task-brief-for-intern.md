# Kettle & Co. – Database validation task

## Setup
Load `kettle_db_setup.sql` into any SQL environment you prefer (DB Fiddle, SQLite Online, or a local MySQL/PostgreSQL/SQLite install). The script drops and recreates the tables, so you can re-run it any time.

## Tables
- customers (customer_id, name, email, country, created_at)
- products (product_id, name, category, price)
- orders (order_id, customer_id, order_date, status, subtotal, discount, shipping, tax, total)
- order_items (item_id, order_id, product_id, quantity, unit_price)

## Business rules (the same ones the shop is built on)
1. Every order belongs to an existing customer, and every order item belongs to an existing order and product.
2. Every order has at least one item.
3. Quantity per item is between 1 and 10.
4. orders.subtotal = sum of quantity x unit_price for that order's items.
5. Shipping is 5.99, or 0 when the subtotal is 50.00 or more.
6. A promo code gives 10% off the subtotal and can be used once, so discount is never more than 10% of the subtotal.
7. Tax is 8% of (subtotal - discount).
8. total = subtotal - discount + shipping + tax.
9. Emails should be unique per customer (ignoring upper/lower case) and are required.
10. Order dates cannot be in the future.
11. unit_price should normally match the current product price. If it doesn't, decide whether it is a defect or a legitimate price change and justify your view.

## Your job
The data contains defects. Find them with SQL.
1. Write one query per business rule that returns the rows breaking it.
2. For every defect you find, write a short bug report: the query you used, the affected rows, expected vs actual, and your severity rating.
3. Answer two questions: (a) which defect would you escalate first and why, and (b) what database constraints or application checks would have prevented it?
