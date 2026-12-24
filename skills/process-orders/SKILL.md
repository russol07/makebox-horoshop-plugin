---
name: process-orders
description: Review Horoshop (Хорошоп) orders, change statuses and the paid flag, and write tracking numbers (ТТН) into orders. Use for "show new orders", "покажи нові замовлення", "зміни статус замовлення", "познач оплаченим", "додай ТТН", "новые заказы".
---

# Process orders

Read the [Horoshop field guide](../../references/horoshop-field-guide.md) and the [store rules](../../references/store-rules.md).

1. New orders: `list_orders` with `status: [1]` or a date range (`from`, `to`). Summarise: number, buyer, items, sum, delivery and payment, paid or not.
2. Details with delivery data (the waybill): `get_order`. Status names and custom statuses: `list_order_statuses`.
3. Change status or the paid flag: show the orders and the change, then `update_orders` with `confirm: true`. Read `response.log` and report failures.
4. Tracking number from another service: `update_orders` with `tracking_code` (or `own_tracking_code` when the store supports it), then `get_order` to read it back.

## Ship an order
Prepare the delivery data from the order: buyer, phone, town, branch, who pays for delivery and cash on delivery. If the seller already has a delivery connector in this chat and asks to use it, create the waybill there after approval. Otherwise the seller creates it in the carrier's own service. Then write the number into the order with `update_orders`.

Horoshop has no API for creating orders; new orders come from the store.
