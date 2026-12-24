---
name: write-product-texts
description: Write or improve Horoshop (Хорошоп) product names, descriptions, SEO titles and SEO descriptions in Ukrainian and Russian from the seller's facts. Use for "write a product description", "напиши опис товару", "SEO для товарів", "переклади товари", "описание товара".
---

# Write product texts

Read the [store rules](../../references/store-rules.md).

1. Read the product: `list_products` by `articles` with title, description, short_description, seo_title, seo_description, brand, color, images.
2. Collect facts: material, size, colour, what is in the box, care, compatibility, warranty. Take them from the product and the seller. If an important fact is missing, ask one question with all missing facts together. Never guess a material, size, certificate or country.
3. Write for each store language:
   - **title**: what it is + key feature + brand or model + size or colour. The word buyers search for goes first. No capitals, no "купити", no "найкращий".
   - **description**: first two sentences say what it is and who it is for; then a list of characteristics; then what is in the box and care. Simple HTML only: `<p>`, `<ul>`, `<li>`, `<strong>`.
   - **seo_title**: main phrase first, about 60 characters.
   - **seo_description**: one or two factual sentences, about 150 characters.
   - Russian text is a natural translation of the same facts, not a second version with other claims.
4. Variants (`parent_article`): keep one description for the base product and show only the difference in the variant name.
5. Show the current and the new text for each product. Start with one product; after the seller likes the style, continue in groups of up to 20.
6. After approval: `upsert_products` with `confirm: true` and only the changed fields. Read `response.log`, then read one product back.

Do not change the article, price or `slug` here. A new `slug` changes the page address, so change it only when the seller asks and understands that.
