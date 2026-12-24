# Connection and plan

- Store Manager for Horoshop by MakeBox is its own app with its own account page: https://ua.makebox.ai/account/horoshop. The plan, the store, the demo store and the assistants' access are all there.
- The seller connects the store on that page with Horoshop API access: the shop address, and the login and password of a separate admin created only for MakeBox in the Horoshop admin (Settings → Admins). Horoshop documents no API keys or OAuth, so this is its API credential. MakeBox receives it, checks it and stores it encrypted. The assistant never sees it and must never ask for it in the chat.
- The Horoshop API is available on the Pro and B2B plans of Horoshop.
- `get_account_status` shows whether the app is active and the API access works, and gives the page link.
- Problems that keep happening: sales@makebox.ai.
