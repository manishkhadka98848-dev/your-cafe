# Your Cafe — QR Ordering and Management

A responsive QR-based cafe ordering application with customer ordering, live order updates, admin order management, menu management and table QR generation.

## Included
- 12 sample tables (T-01 to T-12), each with a generated QR code
- Customer menu, categories, search, cart and special instructions
- Cash-at-counter and online-payment order selection
- Live customer order status through Socket.IO
- Admin dashboard for orders, sales summary and menu availability
- Kitchen workflow through order status controls (accepted, preparing, ready)
- Staff workflow through ready and served status updates
- Persistent JSON data file for local/single-instance pilot

## Run locally
1. Install Node.js 18 or newer.
2. Clone the repository and enter its folder.
3. Run npm install.
4. Copy .env.example to .env.
5. Change ADMIN_PASSWORD in .env.
6. Run npm start.
7. Open http://localhost:3000 and staff dashboard at http://localhost:3000/admin.html.

The data/database.json file is created on first run and is excluded from Git.

## Deployment
Deploy as a Node.js service on a host with persistent disk and WebSocket support. Set CAFE_NAME, ADMIN_PASSWORD, PUBLIC_URL and CURRENCY as environment variables. PUBLIC_URL must be the public HTTPS URL before generating printable QR codes.

## Payment limitations
Cash orders work. The online option currently creates an order marked awaiting-online-payment. It does NOT charge cards or wallets yet. To take real eSewa/Khalti payments, register merchant accounts and implement the provider's current checkout and server-side callback/signature verification. Do not commit payment secrets or place them in browser JavaScript.

## Production notes
The included JSON file store is intended for development and a small single-instance pilot, not concurrent multi-instance commercial traffic. Before production, migrate to PostgreSQL or MongoDB, add staff roles and separate accounts, HTTPS, rate limiting, backups, audit logs, and tested payment callbacks. Never deploy with the default admin password.
