---
name: check-payments
description: Compare a bank statement or a list of payments from the seller with unpaid Horoshop (Хорошоп) orders and mark the confirmed ones as paid after approval. Use for "check payments", "звір оплати", "хто не оплатив", "неоплачені замовлення", "познач оплачені за випискою", "сверь оплаты".
---

# Check payments

Read the [store rules](../../references/store-rules.md).

1. Unpaid orders: read all orders of the period with `list_orders` (all pages; it has no filter by payment), then keep those with the paid flag 0 that are not cancelled. Separate cash on delivery: that money comes after the parcel is received.
2. Payments: use only the statement or table the seller attached or pasted. This plugin has no access to a bank. Never ask for bank logins, card numbers or codes.
3. Compare by order number in the payment comment, sum, date and payer's name:
   - **match**: the order number and the sum agree;
   - **probable**: the sum and date agree and only one order fits, but there is no order number;
   - **check**: the sum differs, several orders fit, or one payment covers several orders;
   - **no order** and **no payment**.
4. Show the groups with the order number, order sum, payment sum and difference. Do not print the full statement again.
5. Offer to mark only the matches. The seller confirms the probable ones one by one. After approval: `update_orders` with `paid: true`, then read the orders back.
6. For orders without payment, write a short polite reminder the seller can send. The plugin does not send messages.

A screenshot of a transfer from a buyer is not proof that the money arrived. The plugin does not move money or issue refunds or fiscal receipts.
