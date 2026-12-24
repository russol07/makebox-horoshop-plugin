---
name: run-store-day
description: Start here for a general Horoshop (Хорошоп) request such as "what is new in my store", "plan my day", "що нового в магазині", "з чого почати" or "что нового в магазине". Reviews orders that need action, stock problems and the next step for the store.
---

# Run the store day

Read the [store rules](../../references/store-rules.md).

1. `get_account_status`. If `next_step` is not `ready`, follow [connect Horoshop](../connect-horoshop/SKILL.md) and stop here.
2. Status names: `list_order_statuses`. If it returns `horoshop-function-unavailable`, use the standard ids from the field guide.
3. Orders that wait, with `list_orders` and `details: true`:
   - new (status 1), oldest first;
   - processing (status 2) without a tracking number;
   - delivering (status 6) created more than 7 days ago.
4. Give one short table: order, days waiting, buyer's first name, sum, paid or not, what is missing. Do not print phones or addresses unless the seller asks.
5. Offer at most three next steps, the most urgent first, for example: "Confirm 4 new orders", "Add tracking numbers to 2 orders", "Check stock for the products in these orders".
6. Do only what the seller chooses, through [process orders](../process-orders/SKILL.md) or [manage the catalog](../manage-catalog/SKILL.md).

If there is nothing waiting, say so in one sentence and offer a [catalog check](../check-catalog/SKILL.md). Never fill the report with invented tasks.
