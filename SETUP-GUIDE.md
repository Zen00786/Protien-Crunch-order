# Setup and deployment

The code is ready for owner-side Google setup. The project does not contain a configured Sheet ID or deployed Web App URL, and no admin password is prefilled.

## 1. Create the spreadsheet and connect Apps Script

1. Create a Google Sheet and keep it private. Copy the spreadsheet ID from the URL, between `/d/` and `/edit`.
2. From that Sheet choose **Extensions → Apps Script**. This creates a spreadsheet-bound script, which the password setup function uses to show a private prompt.
3. Replace the editor contents with the complete `apps-script/Code.gs` file from this project, save it, and open **Project Settings → Script properties**.
4. Add `SPREADSHEET_ID` with the copied ID. Save. No other secret or password is required by hand.
5. Select `initialize` in the Apps Script function menu and press Run. Review and authorize the Google Sheets access as the Sheet owner. This creates all seven tabs and headers and seeds the verified products from both revised menu images into Menu. It will not overwrite a non-empty Menu tab.
6. From the Apps Script function menu, select `setAdminPassword` and press Run. Enter a unique password of at least 12 characters in the prompt. The script stores a random salt and salted SHA-256 hash in Script Properties, not the clear password. To change it later, run the same function again. Do not type the password into code or `config.js`.

## 2. Deploy the backend

1. In Apps Script choose **Deploy → New deployment → Web app**.
2. Set **Execute as: Me** and **Who has access: Anyone**. Public access is needed for anonymous customer order and tracking requests; all admin actions still require a server-issued session.
3. Deploy and accept Google's authorization prompts. Copy the Web App URL ending in `/exec`.
4. Paste the URL as the `appsScriptUrl` value in `config.js`. This endpoint URL is public; the Sheet ID and password remain in Script Properties.
5. For future Apps Script edits, use **Deploy → Manage deployments → Edit → New version → Deploy**. The `/exec` URL normally stays the same.

## 3. Open locally and deploy the website

For a local laptop preview, open PowerShell in this project folder and run `python -m http.server 8000`, then visit `http://localhost:8000/` or `http://localhost:8000/admin.html`. Keep the server running in that window. GPS works on localhost in modern browsers. Without the deployed Apps Script URL, the menu preview works from local data but login, saving orders, live menu sync and tracking correctly report that the backend is not configured.

To publish, push the contents of this project folder to the repository's GitHub Pages source and enable Pages. Keep relative paths unchanged. Set `appsScriptUrl` before publishing. Use the HTTPS Pages URL for GPS and PWA support.

## 4. Test the real connection

1. Open the `/exec` endpoint; it should return a small service JSON response.
2. Load the website and check that both revised menu sections show products and prices. The public menu is read from the seeded Menu tab.
3. Open `admin.html`, sign in with the password just set, edit a test product, and confirm its Menu row changes. The customer menu should reflect the edit after its short cache window.
4. Place one small COD test order from a GPS location within 1.5 km. Wait for the server confirmation page, then verify the order and delivery rows in the private Sheet.
5. Open the tracking link and enter the order's phone. Confirm status appears with no address or phone returned publicly. Update the order in Admin and verify tracking changes.
6. Test a GPS point outside 1.5 km. The customer page should stop checkout, and Apps Script independently rejects an out-of-zone request.

## PWA

Open the HTTPS site on Android Chrome and choose **Install app** or **Add to Home screen** from the browser menu. The service worker caches the static app and revised local menu catalogue; order submission and tracking still require internet and a live backend. Increment the cache version in `service-worker.js` after future releases.

## Limits

Google Apps Script authorization, Sheet ownership, Web App deployment, and GitHub Pages publishing require the owner's accounts. I have not claimed those external steps are complete. COD is the only payment method; no paid WhatsApp API or payment provider is connected.
