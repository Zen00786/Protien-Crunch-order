# Admin guide

## Open and sign in

- Local preview: from this folder run `python -m http.server 8000`, then open `http://localhost:8000/admin.html`.
- After publishing: open `<your GitHub Pages URL>/admin.html` over HTTPS.
- Admin sign-in only works once `config.js` contains the deployed Apps Script `/exec` URL and `setAdminPassword` has been run from the spreadsheet-bound Apps Script editor. No password is shipped in frontend code.
- To establish or change the password, open the Google Sheet → Extensions → Apps Script → select `setAdminPassword` → Run → enter a unique password of at least 12 characters. A salted hash is saved in Script Properties. If the login says the backend is not configured, finish SETUP-GUIDE first.
- Use **Sign out** in the page header. It revokes the server session and clears the browser's session token. Sessions also expire after six hours.

## Orders and customers

Orders shows order date, customer contact and delivery address, items/variations/add-ons, server-calculated total, delivery distance and pin, payment state and order state. Search or filter, set order/payment status, and press Save. Cancelling prompts first. WhatsApp links open prefilled messages for the administrator to review and send. Customer rows show name, mobile, order count and last order. The customer tracking page verifies order ID plus mobile, and returns only status, item summary and total.

## Menu

The Menu tab is seeded from `menu-data.js` and the revised posters by `initialize()`. Admin edits and direct Sheet edits both feed the public menu. Add/edit fields support Main/Diet, category, description, base price, JSON variations, JSON add-ons, availability, bestseller, new label and display order. Variation example: `[{"name":"Small","price":99},{"name":"Large","price":149}]`. Add-on example: `[{"name":"Additional egg","price":25}]`. Deactivate is a soft delete, so historic order snapshots remain intact.

## Advertisements and settings

Ads can be created, edited and disabled, with destination, date range and display order. The customer placement is labelled Sponsored. Settings control the cafe coordinates, delivery radius and WhatsApp number. Current values are `12.33935160601157`, `76.650532001926`, `1.5 km`, and `+918105307837`.
