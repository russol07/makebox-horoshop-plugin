# Horoshop field guide

- **Texts per language:** `title`, `description`, `seo_*` take one string for all languages or an object such as `{"ua": "…", "ru": "…"}`.
- **Article** is the product key. `parent_article` links a modification (variant) to its base product.
- **Category:** `parent` is a category id from `list_categories` (recommended) or a path "Section / Subsection". Required for a new product.
- **Availability:** `presence` ("В наявності", "Немає в наявності", "Очікується" or a status of the store) only when warehouse stock accounting is off; with it on, use `residues` [{warehouse, quantity}], where warehouse is the warehouse's sync name.
- **Order statuses:** 1 New, 2 Processing, 3 Delivered, 4 Not delivered, 6 Delivering, plus the store's own (`list_order_statuses`). `paid` is the paid flag.
- **Partial results:** writes answer `OK` or `WARNING` with `response.log`, one row per article, order or email.
- **Paging:** `offset` and `limit` (products up to 500 per page).
- **Not in the Horoshop API:** creating orders, deleting products or customers.
