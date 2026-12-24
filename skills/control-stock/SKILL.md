---
name: control-stock
description: Find Horoshop (Хорошоп) products that are running out, already sold out or not selling, using recent orders and current stock, and prepare a purchase list. Use for "what to reorder", "що закінчується", "що замовити у постачальника", "залишки на складі", "які товари не продаються", "что заканчивается", "какие товары лежат и не продаются".
---

# Control stock

Reading and planning. Read the [store rules](../../references/store-rules.md).

1. Agree on the period for sales (30 days unless the seller says otherwise), the supplier's delivery time and the reserve in days.
2. Sales: `list_orders` for the period, all pages, each `order_id` once, without not delivered orders (status 4) and cancelled ones (a store's own status: check `list_order_statuses` or ask). Add up the quantity by article.
3. Stock: `list_products`, all pages, fields title, presence, residues, price, display_in_showcase, parent_article. Add up `residues` over all warehouses.
4. If the store uses `presence` and not `residues`, quantities are unknown. Show only sold-out and most-ordered products, and say that the days left cannot be calculated.
5. For each product: sales per day = quantity sold / days; days left = stock / sales per day; to order = sales per day × (delivery time + reserve) − stock, rounded up, not below 0.
6. Report in groups:
   - sold out, but ordered in the period;
   - will run out before a new delivery arrives;
   - in stock with no sales in the period;
   - shown as available with zero stock.
7. Variants (`parent_article`): calculate each size or colour separately, group them under the base product and give a total.
8. Give the purchase list: article, name, stock, sold, days left, to order. Mark products with fewer than 5 sales as "little data".
9. To correct stock or hide a sold-out product, use [manage the catalog](../manage-catalog/SKILL.md), with its own approval.

New orders may already be reserved or not yet subtracted from stock, depending on the store settings. Ask the seller if it changes the result. The numbers describe the past, not future demand.
