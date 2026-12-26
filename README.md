# Protein Crunch ordering platform

Existing vanilla JavaScript, HTML, CSS, Google Apps Script and Google Sheets application. The revised menu images in `assets/` are transcribed into [menu-data.js](menu-data.js) and seeded into the Sheets Menu tab by `initialize()`. Once configured, the Sheet is authoritative for customer display, admin edits and server-side order prices.

## Features

- Main and Diet menus, category navigation, search, product variations, add-ons, persistent cart and responsive checkout.
- Required GPS delivery pin with Haversine distance check in browser and independently in Apps Script against a 1.5 km radius.
- Server-calculated prices, private Sheets order storage, unique tracking ID, idempotency key and verified public tracking.
- Responsive admin dashboard with orders, customer list, menu editing, advertisements, business settings, payment/order status and server login.
- PWA manifest, static shell caching and clear offline restrictions. Free WhatsApp click-to-chat links; no automated delivery claim.

## Files

- `index.html`, `app.js`, `menu-data.js`, `styles.css`, `config.js`: customer ordering app and revised menu data.
- `admin.html`, `admin.js`: authenticated management dashboard.
- `track.html`: customer order lookup.
- `apps-script/Code.gs`: Apps Script API, initialization/seeding, validation and admin operations.
- `manifest.webmanifest`, `service-worker.js`, `assets/icon.svg`: PWA.
- `SETUP-GUIDE.md`, `ADMIN-GUIDE.md`, `DATA-STRUCTURE.md`: setup and operation instructions.

## Deployment state

Google Sheet creation, Script Properties, owner authorization, Apps Script deployment and GitHub Pages publishing must happen in the owner's accounts. `config.js` currently has an empty `appsScriptUrl` because no live deployment was available to verify. Customer menu preview works locally; order submission, login and tracking require the configured online backend. No admin password is included or assumed.

Read [SETUP-GUIDE.md](SETUP-GUIDE.md) before going live. No paid services or dependencies are required.
