# Data structure

`initialize()` creates the following tabs and headers, then seeds Menu from the revised Main and Diet posters represented in `menu-data.js` if that tab has only its header row:

| Sheet | Purpose |
|---|---|
| Dashboard | Reserved summary sheet; live totals are computed by the admin API |
| Orders | Order identity, customer contact/address, item JSON, server total, payment/status, delivery point and idempotency key |
| Menu | Product ID, menu type, category, name, description, base price, variations/add-ons JSON, availability, labels, order, image and soft-delete flag |
| Customers | Phone, name, last order and order count |
| Delivery | Private order coordinates, server distance and eligibility |
| Settings | Reserved tab for future tab-backed settings; current settings are Script Properties |
| Advertisements | Ad ID, title, image, description, URL, enabled, order and schedule |

Variations and add-ons are arrays of objects with `name` and numeric `price`. For products with size-specific prices, put each selectable size in variations; backend order totals use the selected sheet price and add-on prices. Orders store an item snapshot so later menu edits do not rewrite history.

Weekend desserts appear as a Diet menu note because the supplied artwork gives no dessert names or prices. They are not added as purchasable products. If products or prices change in Admin/Sheets, the Menu tab becomes authoritative; rerunning `initialize()` does not overwrite populated menu rows.

Customer tracking validates both order ID and the final ten digits of the registered phone. It returns status, item summary and total only. Coordinates and delivery addresses remain admin-only.
