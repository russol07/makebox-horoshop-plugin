---
name: run-promotion
description: Plan, start and end a sale in a Horoshop (Хорошоп) store - choose products, calculate the sale price and the old price, add a sticker, and return the prices when the sale ends. Use for "make a sale", "зроби акцію", "знижка на категорію", "розпродаж", "Чорна п'ятниця", "заверши акцію", "сделай акцию".
---

# Run a promotion

Read the [store rules](../../references/store-rules.md).

## Start a sale
1. Agree on: products or category, discount, start and end date, rounding, sticker. Ask for everything missing in one question.
2. Read all chosen products page by page with `list_products` (fields: title, price, price_old, discount, presence, residues, currency, icons). Do not calculate from memory.
3. Leave out and list separately: products that are sold out, have a price of 0, or already have a higher `price_old` (they are on sale now).
4. Calculate from the current price: `price_old` = current price, `price` = sale price. Do not also set `discount`, or the discount may apply twice. Do not raise the old price to make the discount look bigger.
5. Show the table: article, name, price now, sale price, old price. The API does not know the purchase cost, so ask the seller to check the lowest margins.
6. Sticker, if wanted: take the exact name from `list_icons` and send it together with the product's current stickers. If the products came back without an `icons` field, ask the seller which stickers they have now, because the new list may replace them.
7. After approval change one product with `upsert_products`, read it back, and let the seller look at the page. Then send the rest in groups of up to 100.
8. Give the seller the **return table** (article, price before, stickers before) and ask them to save it: it is needed to end the sale. Nothing starts or ends by itself on a date.

## End a sale
1. Take the return table. Without it, use `price_old` as the previous price, and say that this is an assumption.
2. Read the current products. If a price was changed after the sale began, ask about it separately.
3. Show: article, sale price, price after. After approval write the price, set `price_old` to 0 and send the stickers without the sale one. Do one product first and ask the seller to look at its page: the old price must disappear, not show as 0. Then do the rest and read several back.

Never promise how much a sale will bring.
