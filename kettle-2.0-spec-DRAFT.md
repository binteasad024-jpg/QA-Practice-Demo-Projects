# Kettle & Co. 2.0: Accounts, Loyalty, Returns and Gift Cards
**Product Requirements Document, v0.3 DRAFT**
**Author:** Product team | **Status:** Awaiting QA review | **Target release:** end of Q4

---

## 1. Overview
Kettle & Co. 2.0 adds customer accounts, a loyalty programme, returns and refunds, and gift cards to the existing web shop. It is for customers on desktop and mobile web. Everything in version 1 (shop, cart, promo code SAVE10, checkout) continues to work as it does today unless stated below.

## 2. Registration and account
- **R-2.1** Customers can register with an email address and a password.
- **R-2.2** An email address can only be used for one account.
- **R-2.3** The password must be strong.
- **R-2.4** After registering, the customer receives a verification email. If the email is not verified within 24 hours, the account is deleted.
- **R-2.5** Customers aged 13 and over may register.
- **R-2.6** Customers can update their name, email address, and delivery address from the profile page.
- **R-2.7** Customers can delete their account at any time. Order history is kept for 7 years for tax purposes.
- **R-2.8** After 5 failed login attempts, the account is locked for 15 minutes.

## 3. Password reset
- **R-3.1** A customer can request a password reset link by entering their email address.
- **R-3.2** The system displays a message saying whether or not an account exists for that email address.
- **R-3.3** The reset link is valid for 1 hour and can be used once.
- **R-3.4** The new password must be different from the customer's previous passwords.
- **R-3.5** After a successful reset, the customer is logged in automatically.

## 4. Loyalty points
- **R-4.1** Customers earn 1 point for every $1 spent.
- **R-4.2** Points are added to the customer's balance when the order is placed.
- **R-4.3** Points appear in the customer's account after the order is delivered.
- **R-4.4** 100 points can be redeemed for $5 off an order.
- **R-4.5** Points expire after 12 months.
- **R-4.6** Points can be redeemed on any order.
- **R-4.7** A customer's points balance can never go below zero.
- **R-4.8** Gold customers earn double points.

## 5. Returns and refunds
- **R-5.1** Customers can return items within 30 days of purchase.
- **R-5.2** Returns are accepted within 14 days of delivery for items in their original condition.
- **R-5.3** Opened tea cannot be returned.
- **R-5.4** Refunds are issued to the original payment method within a reasonable time.
- **R-5.5** Shipping is refunded only when the entire order is returned.
- **R-5.6** Discounts are refunded proportionally.
- **R-5.7** Loyalty points earned on returned items are deducted from the customer's balance.
- **R-5.8** Customers can cancel an order at any time before it ships.
- **R-5.9** Return requests must be approved by customer support.
- **R-5.10** The refund amount can never exceed the amount the customer paid.

## 6. Gift cards
- **R-6.1** Customers can buy gift cards worth $10, $25, $50, or $100.
- **R-6.2** The gift card is emailed to the recipient immediately after purchase.
- **R-6.3** A gift card can cover part of an order, with the rest paid by card.
- **R-6.4** Gift cards never expire.
- **R-6.5** Gift cards cannot be refunded.
- **R-6.6** Each gift card has a unique 12-character code.
- **R-6.7** A balance check page lets anyone enter a gift card code to see its remaining balance.

## 7. Non-functional requirements
- **R-7.1** The site must load quickly.
- **R-7.2** The system must handle a large number of users.
- **R-7.3** The site must work on all modern browsers and mobile devices.
- **R-7.4** Sensitive data must be protected.
- **R-7.5** For security, the system must not reveal whether an email address is registered.
- **R-7.6** After 3 failed login attempts, the account is locked.
- **R-7.7** When a password is changed, all of the customer's sessions are logged out.
- **R-7.8** The site shall be accessible.
- **R-7.9** All prices are shown in USD.

## 8. Notifications and terms summary
- **R-8.1** Customers receive an email for every important event.
- **R-8.2** Emails are sent in the customer's language.
- **R-8.3** Customers can opt out of marketing emails.
- **R-8.4** *Terms summary shown at checkout:* "Gift cards are valid for 24 months from purchase."

## 9. Migration of existing customers
- **R-9.1** Existing customers from version 1 are matched to new accounts by email address.
- **R-9.2** Existing orders are linked to the matching account.
- **R-9.3** On first login, existing customers are asked to set a password.

## 10. Out of scope
- Guest checkout remains unchanged.
- Native mobile apps.
- Multi-currency pricing.
