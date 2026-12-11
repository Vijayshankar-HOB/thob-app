# THE HOUSE OF BARBER — GitHub Pages Android App (PWA)

## 1. Update Google Apps Script Backend
1. Open your Google Apps Script project (`Code.gs` & `Index.html`).
2. Update `Code.gs` with the new `Code.gs` (which adds `doPost` JSON API support).
3. Click **Deploy → Manage deployments → Edit (pencil icon) → New version → Deploy**.
   - Make sure **Who has access** is set to **Anyone** (your THOB Username/PIN/Token login protects all salon data).
4. Copy the **Web app URL** (`https://script.google.com/macros/s/.../exec`).

## 2. Optional: Pre-fill Backend URL
Open `pwa-config.js` and paste your Web app URL inside `gasApiUrl: '...'` (or leave blank and paste once inside the app's **Connect Salon Backend** button).

## 3. Upload to GitHub Pages (Free HTTPS Hosting)
1. Create a new GitHub repository (e.g., `thob-app`).
2. Upload all files & `icons/` folder from this directory (`index.html`, `manifest.json`, `sw.js`, `pwa-config.js`, `icons/...`).
3. Go to **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **(root)** → click **Save**.
4. Wait ~1 minute and open `https://<your-username>.github.io/thob-app/`.

## 4. Install as Full-Screen Android App
1. Open your GitHub Pages link in **Google Chrome** on Android.
2. Tap **Install THOB Android App** (or Chrome menu `⋮` → **Install app**).
3. It installs into your Android App Drawer with the **THOB** icon, splash screen, and zero browser bar!
4. Tap **Copy Staff Link** inside **Connect Salon Backend** to send a 1-tap auto-connected link to staff on WhatsApp.
