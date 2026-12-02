# Project memory

## Product intent & audience

- E-commerce store named **JOVIT** selling beauty products online.
- Admins manage catalog (products, categories, admin accounts) and process orders/support tickets.
- Customers browse, cart, checkout, pay, and raise support tickets.
- Planned: replace the internal database with an external **Inventory** service via API; frontend stays unchanged.

## Brand personality & voice

- Beauty-product retail brand; functional, product-forward presentation.

## Visual design & UX direction

- Next.js frontend with 30+ pages covering browsing, cart, checkout, account, admin catalog/order/ticket management.
- Guest cart and signed-in cart flows both supported.
- Admin UI separate from customer-facing pages.

## Decisions, constraints & rationale

- Framework: **Next.js**.
- Payment provider: **Monnify** (payment path documented in flow).
- Data models in current DB: User (addresses, wishlist, saved cards), Product (variants, discounts), Category (tree), Cart, Order (payment + delivery status), Support Tickets.
- Architecture direction: move all persistence to external Inventory API; no local DB in the future system; admin accounts also sourced from Inventory.
- Inventory API contract drafted with ~18 endpoints (products CRUD, categories, orders w/ stock reservation, customer signup/login, admin accounts) plus webhooks for stock/product changes.
- Rollout constraint: frontend must not change during Inventory integration (phased plan).
- Documentation delivered as styled HTML in `/description` folder at root: `schema.html`, `flow.html`, `requirements.html`.
- Truthfulness constraint honored: user requested reservation/rooms/dishes/drinks/menus/open-kitchen docs, but those features do not exist in this codebase; documented the real store system instead.
- Existing code has documented security gaps relevant to whoever extends it.

## Open questions & assumptions

- Assumption: the reservation/restaurant features the user described may exist in a different project version (Version History) — not in the current codebase.
- Open: exact Inventory API auth strategy and webhook signing mechanism not yet specified in detail.
- Open: whether stock reservation on order should be time-limited or confirmed-at-payment.
- Open: migration sequence for existing DB records into Inventory not finalized.