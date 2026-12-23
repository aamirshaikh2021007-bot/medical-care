# Medical Care — Pharmacy Management starter

## What is included
- Mobile-first dashboard
- Batch-wise inventory
- Purchase / stock receiving
- Sales billing records
- Expiry and low-stock alerts
- Basic sales and stock-value report
- JSON backup and restore
- PWA service worker for app-shell caching

## Run locally
Open `index.html` in a browser for basic testing. For PWA/offline installation, serve it over HTTPS (for example GitHub Pages or another HTTPS static host).

## Publish using GitHub Pages
1. Create a GitHub repository named `medical-care`.
2. Upload `index.html`, `manifest.json`, `sw.js`, and `README.md` to the repository root (not inside another folder).
3. In the repository, open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch.
5. Select `main` and `/ (root)`, then Save.
6. Wait for the published HTTPS URL and open it in Chrome.
7. In Chrome, use menu → Add to Home screen / Install app.

## Important limitations — read before real use
This is a local-only starter, not a production pharmacy system. Data is stored in browser localStorage on this device. Clearing browser data, changing phone, or using another browser can lose access to the records. Export JSON backups regularly.
- There is no cloud database, cloud sync, user authentication, GST-compliant invoice, barcode reader, supplier ledger, returns, or audited stock movement yet.
- Offline cache works after the app has been opened online once. Browser storage is not a guaranteed backup.
- Validate pricing, tax treatment, medicine-sale rules, and recordkeeping with a qualified pharmacy/accounting professional before using for real transactions.
- Do not store patient medical histories or sensitive personal data in this starter.
- Test using dummy products and transactions before entering actual stock.
