---
name: manage-catalog
description: Find and edit Horoshop (Хорошоп) products and categories - create products, change names, prices, old prices, discounts, availability or stock per warehouse, images, stickers and SEO, move products between categories and manage bundles. Use for "update prices", "онови ціни", "зміни залишки", "зроби знижку", "додай товар", "створи комплект", "обнови цены".
---

# Manage the catalog

Read the [Horoshop field guide](../../references/horoshop-field-guide.md) and the [store rules](../../references/store-rules.md).

1. Find: `list_categories` (category tree, `parent` 0 is the root), `list_products` by `category_id`, `articles` or `shown`; ask only for the `fields` you need.
2. Edit: build a table (article, field, old value, new value), get approval, then `upsert_products` with `confirm: true` (up to 100 per call). Report `response.log` per article.
3. Create: write the full product from facts the seller gave (article, Ukrainian and Russian name and description, category id, price, availability or stock, images by public URL), mark it as NEW in the table, get approval, then `upsert_products`.
4. Move to another category: `upsert_products` with the article and the new `parent` (category id); extra categories go in `alt_parent`.
5. Availability: `presence` only when the store does not keep warehouse stock; otherwise `residues` per warehouse.
6. Stickers: names from `list_icons`. Bundles: `upsert_product_sets` and `remove_product_sets`, each after approval.

Never promise more views or sales from text changes.
