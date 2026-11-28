# MakeBox for Horoshop

Run your Horoshop online store from Claude: orders, statuses, the paid flag and tracking numbers, products by article with prices, discounts, stock, images, stickers, SEO and categories, bundles and customers. You approve every change.

Also searched as: Хорошоп, Horoshop.ua, Хорошоп API, адмінка Хорошоп.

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
1. Sign in at https://ua.makebox.ai with your MakeBox login and choose a plan that includes Horoshop.
2. In the Horoshop admin (Settings → Admins) create a separate admin for MakeBox. On https://ua.makebox.ai/account/connections paste the shop address and that admin's login and password. They are checked right away and stored encrypted; the assistant never sees them. The Horoshop API is on the Pro and B2B plans of Horoshop.
3. Install this plugin (it adds the connector `https://ua.makebox.ai/mcp/horoshop`) and sign in when Claude asks.

## What is included
- Agent `makebox-horoshop-manager`.
- Workspace panel beside the chat (`open_workspace`): orders with status, paid flag and tracking number, products by category with price, old price and stock, customers with discount cards.
- Skills: connect and status, process orders, manage the catalog, manage customers and settings.
- Field guide: languages, articles, categories, availability and stock, statuses, partial results.

## Works with MakeBox for Nova Poshta
With both connectors in one chat, the assistant can take an order, create a Nova Poshta waybill after your approval and write its number back into the Horoshop order.

## Safety
- Every change is shown to you and sent only with your explicit approval.
- MakeBox does not store your buyers' names, phones or addresses.

## Support
sales@makebox.ai

MakeBox for Horoshop is a product of MakeBox AI (Cyfra LLC). It is not affiliated with, endorsed or sponsored by Horoshop.
