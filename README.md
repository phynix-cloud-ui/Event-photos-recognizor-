# Event Photos (QR + face search)

1. Install Node.js 18+, then in this folder: `npm install`
2. Run: `ADMIN_PASSWORD=yourpassword node server.js` (Windows: `set ADMIN_PASSWORD=yourpassword && node server.js`)
3. Open http://localhost:3000/admin → create event → print the QR → upload photos.
4. Guests scan QR → take selfie → get their photos.

Deploy (Render/Railway/VPS) with HTTPS (needed for camera). Set env vars ADMIN_PASSWORD and BASE_URL (your public URL).
Use a persistent disk for the `data/` folder. Face matching strictness: `THRESHOLD` in server.js (0.45 stricter, 0.55 looser).

## Google Drive as storage
Photos stay in Drive (originals, untouched); the server keeps only face data + file IDs.
1. Google Cloud Console → new project → enable **Google Drive API**.
2. IAM → Service Accounts → create one → Keys → add JSON key. Save it as `service-account.json` in this folder (or set env `GOOGLE_SERVICE_ACCOUNT_JSON`).
3. In Drive, share your event folder with the service account's email (Viewer).
4. Admin page → select event → paste folder link → "Import & scan". Re-run any time to add only new photos.
(Quick alternative: set `GOOGLE_API_KEY` and share the folder as "Anyone with the link".)
Guests always download the original file straight from Drive via your server. HEIC photos can't be scanned by browsers; use JPG.
Tuning: env `STRONG` (default 0.5) and `MAYBE` (default 0.6) set the "Your photos" and "Possible matches" cut-offs.
