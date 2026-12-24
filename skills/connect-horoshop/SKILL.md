---
name: connect-horoshop
description: Check that Store Manager for Horoshop by MakeBox is active and the store is connected, and explain how to add or replace the store connection and what a connector error means. Use for "connect my store", "підключи Хорошоп", "як підключити магазин", "не працює підключення", "подключить Хорошоп".
---

# Connect Horoshop and check the status

Read [connection and plans](../../references/connection-and-plans.md).

1. Call `get_account_status` at the start of any task. `reported_name` names the store and its top-level categories.
2. `next_step`:
   - `connector-not-in-plan`: give the account page from the result.
   - `add-api-key` or `replace-api-key`: give the account page https://ua.makebox.ai/account/horoshop. The seller creates API access for MakeBox (a separate admin in the Horoshop admin, Settings → Admins; never their own login) and enters it on that page. Ask the seller to say when it is done, then check again.
   - `ready`: continue.
3. `horoshop-no-api`: the address did not answer as a Horoshop API; the API is on the Pro and B2B plans of Horoshop.
4. Store access goes only to that page. Never ask for a login, password or code in the chat. If one is pasted, do not use it or repeat it; ask the seller to replace it in Horoshop.
