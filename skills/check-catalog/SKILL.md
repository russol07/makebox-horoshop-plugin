---
name: check-catalog
description: Audit a Horoshop (Хорошоп) catalog without changing it - products without photos, description or SEO, wrong old prices and discounts, zero prices, sold-out products still shown, hidden products in stock and duplicate titles. Use for "check my catalog", "перевір каталог", "аудит магазину", "що виправити в товарах", "проверь каталог".
---

# Check the catalog

Read-only. Read the [store rules](../../references/store-rules.md) and the [field guide](../../references/horoshop-field-guide.md).

1. Ask for the scope only if the store is large: one category or all. Categories: `list_categories`.
2. Read page by page with `list_products` (`limit` up to 500, then `offset`) and only the needed `fields`: title, parent, parent_article, price, price_old, discount, presence, residues, images, description, seo_title, seo_description, display_in_showcase.
3. Check each product:

| Problem | How to see it | Order |
|---|---|---|
| No price | price is 0 or missing on a shown product | 1 |
| False discount | price_old is above 0 but not higher than price | 1 |
| Sold out but shown as available | all `residues` are 0 while `presence` says available | 1 |
| Hidden but in stock | not shown, stock above 0 | 2 |
| No photo | `images` empty | 2 |
| No description | empty after removing HTML tags, in any store language | 2 |
| One language missing | text in `ua` but not in `ru`, only if the store uses both | 3 |
| No SEO title or description | empty `seo_title` or `seo_description` | 3 |
| Same title | several base products with one title | 3 |

4. Report: how many products were checked, how many pages were read, the count for each problem and up to 10 articles as examples. If you stopped before the last page, say that the check is partial.
5. A field that is absent from the answer is "not checked", not "empty".
6. Offer to fix one group at a time through [manage the catalog](../manage-catalog/SKILL.md) or [write product texts](../write-product-texts/SKILL.md). Each fix needs its own approval.

Do not give the store a score and do not predict sales or search positions.
