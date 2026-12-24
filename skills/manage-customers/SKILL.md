---
name: manage-customers
description: Look up Horoshop (Хорошоп) customers, add or update them by email with phone, delivery address, newsletter consent, personal discount and a manager note, and read store settings such as currencies, delivery and payment options. Use for "find a customer", "знайди покупця", "персональна знижка", "способи доставки", "способи оплати", "скидка покупателю".
---

# Manage customers and settings

1. Customers: `list_customers` (by registration date). The result holds personal data: use it only for the seller's request.
2. Add or update: show the customers and fields, get approval, then `upsert_customers` with `confirm: true` (key: email). Log codes: 0 ok, 1 missing fields, 2 invalid, 3 error.
3. Settings: `list_currencies`, `list_delivery_options`, `list_delivery_types`, `list_payment_options`, `list_payment_methods`; B2B stores: `list_customer_groups`, `list_price_levels`.

Never send marketing to customers who did not consent (`newsletter`).
