---
name: report-sales
description: Summarise Horoshop (Хорошоп) sales for a day, week or month from orders - number of orders, sum, average order, paid and unpaid, statuses, best-selling products, delivery and payment methods, compared with the previous period. Use for "sales report", "звіт за тиждень", "скільки продали", "що найкраще продається", "продажі за місяць", "отчёт по продажам".
---

# Report sales

Read-only. Read the [store rules](../../references/store-rules.md).

1. Period: take it from the request; "this week" is Monday to today, Ukrainian time. Compare with the period of the same length right before it.
2. Status names: `list_order_statuses`, or the standard ids from the [field guide](../../references/horoshop-field-guide.md).
3. Read orders with `list_orders` (`from`, `to`, `limit` 500) and increase `offset` until a page returns fewer orders than the limit. If the store ignores `offset` and repeats orders, read shorter date ranges. Count each `order_id` once.
4. Calculate from the orders, never estimate:
   - orders and sum by currency. Do not add different currencies together;
   - average order = sum / number of orders;
   - paid, unpaid, not delivered (status 4) and cancelled, each as number and sum. There is no standard cancelled status: take it from the store's own statuses or ask;
   - top 10 products by quantity and by sum. Orders hold the article of the variant (size, colour): read `parent_article` with `list_products`, add variants up under the base product and show the variants below it;
   - delivery and payment methods.
5. Show the main numbers first, then the comparison, then the products. Say what the sum includes: all orders, or without cancelled ones.
6. Finish with at most three facts that need action, for example "6 unpaid orders are older than 3 days".

This is the value of orders, not profit: purchase cost, delivery and commissions are not in the API. With few orders, do not call a difference a trend. Do not print buyers' names, phones or addresses in a report.
