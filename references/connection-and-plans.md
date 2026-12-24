# Connection and plan

- Store Manager for Horoshop by MakeBox is its own app with its own account page: https://ua.makebox.ai/account/horoshop. The plan, the store, the demo store and the assistants' access are all there.
- The seller adds the store on that page: the shop address, and the login and password of a separate admin created for MakeBox in the Horoshop admin (Settings → Admins), so it can be switched off on its own. They are checked right away and stored encrypted. The assistant never sees them and must never ask for them in the chat.
- The Horoshop API is available on the Pro and B2B plans of Horoshop.
- `get_account_status` shows whether the app is active and the login works, and gives the page link.
- Problems that keep happening: sales@makebox.ai.
