# Store Manager for Horoshop by MakeBox

Manage your Horoshop (Хорошоп) online store from Claude in plain words: orders and tracking numbers, products, prices, discounts and stock, sales, price lists, sales reports, catalog checks and product texts. You approve every change.

**Українською:** керуйте своїм магазином на Хорошопі з чату Claude: замовлення й ТТН, товари, ціни, знижки й залишки, акції, прайси постачальників, звіти з продажів, перевірка каталогу, описи товарів і SEO українською та російською. Кожну зміну підтверджуєте ви.

**По-русски:** управляйте своим магазином на Хорошоп из чата Claude: заказы и ТТН, товары, цены, скидки и остатки, акции, прайсы, отчёты, описания товаров и SEO. Каждое изменение подтверждаете вы.

## Who it is for
For Ukrainian online stores built on Horoshop (Pro and B2B plans with API access) that want orders, catalog and customers managed from one chat.

## What you can ask
Ask in English, Ukrainian or Russian; the assistant answers in your language.

- "Show today's Horoshop orders and mark order 1201 as paid with tracking number 20450000000077."  
  «Покажи сьогоднішні замовлення Хорошопу й познач 1201 оплаченим з ТТН 20450000000077.»
- "Update prices and stock for articles CUP-300-W and PLT-26."  
  «Онови ціни й залишки для артикулів CUP-300-W і PLT-26.»
- "Add a new vase to the Ceramics category with Ukrainian and Russian titles."  
  «Додай нову вазу в категорію «Кераміка» з назвами українською й російською.»
- "Create a bundle of the mug and the plate with a 10% discount."  
  «Створи комплект чашка + тарілка зі знижкою 10%.»
- "Give the customer new@example.com a 5% personal discount card."  
  «Дай покупцю new@example.com персональну знижку 5%.»
- "Check my catalog: which products have no photo, description or SEO?"  
  «Перевір каталог: у яких товарів немає фото, опису чи SEO?»
- "Make a 15% sale on the Mugs category until Sunday."  
  «Зроби акцію −15% на категорію «Чашки» до неділі.»
- "Update prices and stock from this supplier file."  
  «Онови ціни й залишки з цього прайсу.»
- "What is running out and what should I order?"  
  «Що закінчується і що замовити в постачальника?»
- "Give me a sales report for the week."  
  «Зроби звіт з продажів за тиждень.»
- "Open the Horoshop workspace."  
  «Відкрий панель Хорошопу.»

## Install
In Claude Code:

```
/plugin install makebox-horoshop --marketplace russol07/makebox-horoshop-plugin
```

On older Claude Code versions:

```
/plugin marketplace add russol07/makebox-horoshop-plugin
/plugin install makebox-horoshop@makebox-horoshop
```

## How it works
1. Sign in at https://ua.makebox.ai/account/horoshop with Google or your email and start the plan, or turn on the free demo store.
2. Connect your store on the same account page with Horoshop API access that you create for MakeBox. See [Horoshop API access](#horoshop-api-access). The Horoshop API is on the Pro and B2B plans of Horoshop.
3. Install this plugin (it adds the connector `https://ua.makebox.ai/mcp/horoshop`) and sign in when Claude asks.

## What is included
- Agent `makebox-horoshop-manager`: runs the store as a manager would. It chooses the right skill, shows the plan, makes the change after your approval and checks the result.
- Workspace panel beside the chat (`open_workspace`): orders with status, paid flag and tracking number, products by category with price, old price and stock, customers with discount cards.
- 12 skills:
  - `run-store-day`: what is new and what to do first
  - `process-orders`: statuses, the paid flag, tracking numbers
  - `check-payments`: your bank statement against unpaid orders
  - `manage-catalog`: products, prices, stock, categories, bundles
  - `import-price-list`: prices and stock from a supplier's file
  - `run-promotion`: start and end a sale
  - `control-stock`: what is running out and what to order
  - `report-sales`: sales for a day, week or month
  - `check-catalog`: missing photos, texts, SEO and wrong prices
  - `write-product-texts`: names, descriptions and SEO in Ukrainian and Russian
  - `manage-customers`: customers, discounts, store settings
  - `connect-horoshop`: connection and status
- Store rules: how prices, stock, orders and buyers are handled before and after every change.
- Field guide: languages, articles, categories, availability and stock, statuses, partial results.

## What the tools can change
Reading changes nothing. These five tools write to your live store, and only after you approve the exact change:

- `update_orders`: order status, the paid flag and the tracking number.
- `upsert_products`: creates products and changes names, texts, prices, discounts, stock, photos, stickers, SEO and category.
- `upsert_product_sets` and `remove_product_sets`: create, change and delete bundles. The products themselves stay.
- `upsert_customers`: customer details, personal discount and the manager note.

The plugin does not create orders, delete products, take payments or send messages to buyers.

## Data and access
- The plugin talks to one server, `https://ua.makebox.ai/mcp/horoshop`, run by MakeBox. For store data that server calls only the API of your own Horoshop store.
- Claude signs in to MakeBox with OAuth. Your store access is not part of that sign-in and does not pass through the chat, MCP or Claude.
- Order and customer data is read from your store when you ask and passed to the chat. MakeBox does not store your buyers' names, phones or addresses.
- The plugin contains only text files and images. It runs no scripts and installs nothing on your computer.

## Horoshop API access
Horoshop offers its API to outside services. Its [API page](https://horoshop.ua/ua/api/) says: «API платформи Хорошоп - надає стороннім додаткам можливість взаємодіяти з сайтами і базами даних інтернет-магазинів» (the API gives third-party applications the ability to interact with the sites and databases of online stores).

Horoshop documents no API keys and no OAuth. Its [API documentation](https://horoshop.notion.site/api-doc) says to create a login and a password for the API in the store admin: «Логін і пароль - необхідно створити в адмінпанелі сайту, вкладка Налаштування — Адміни».

So the API credential is a login and a password that you create for MakeBox:

- Create a separate admin only for MakeBox. Do not use your own login.
- Enter it in your MakeBox account settings, https://ua.makebox.ai/account/horoshop. MakeBox receives it there and checks it with your store.
- MakeBox stores it encrypted (AES-256-GCM) and uses it only to call your store's API. It is never shown again and never given to Claude.
- A Horoshop admin can do what an admin can do in your store. The connector changes only what [What the tools can change](#what-the-tools-can-change) lists.
- To end access, remove the connection on https://ua.makebox.ai/account/connections or delete that admin in Horoshop.

## Plan
This is a paid service. The current plan is on https://ua.makebox.ai/horoshop. The demo store with sample data works without payment.

## Support
sales@makebox.ai

Store Manager for Horoshop by MakeBox is an independent product of MakeBox AI (Cyfra LLC). It is not affiliated with, endorsed or sponsored by Horoshop. Horoshop is a trademark of its owner.
