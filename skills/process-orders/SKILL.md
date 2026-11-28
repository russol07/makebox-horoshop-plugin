---
name: process-orders
description: Review Horoshop orders, change statuses and the paid flag, write tracking numbers (ТТН) into orders, and ship orders with Nova Poshta when MakeBox for Nova Poshta is connected too.
---

# Process orders

Read the [Horoshop field guide](../../references/horoshop-field-guide.md).

1. New orders: `list_orders` with `status: [1]` or a date range (`from`, `to`). Summarise: number, buyer, items, sum, delivery and payment, paid or not.
2. Details with delivery data (the waybill): `get_order`. Status names and custom statuses: `list_order_statuses`.
3. Change status or the paid flag: show the orders and the change, then `update_orders` with `confirm: true`. Read `response.log` and report failures.
4. Tracking number from another service: `update_orders` with `tracking_code` (or `own_tracking_code` when the store supports it), then `get_order` to read it back.

## Ship with Nova Poshta
If MakeBox for Nova Poshta is connected in the same chat: take the buyer, phone, town and branch from the order, prepare the waybill there and get approval; after it is created, offer `update_orders` with the waybill number.

Horoshop has no API for creating orders; new orders come from the store.
