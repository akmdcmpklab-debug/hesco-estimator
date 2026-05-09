# HESCO Bill Estimator — PWA

## Deploy to GitHub Pages (5 minutes)

1. Go to https://github.com and sign in (or create free account)
2. Click **"New repository"** (top right, + button)
3. Name it: `hesco-estimator`
4. Set to **Public**, click **Create repository**
5. Click **"uploading an existing file"** link
6. **Drag and drop ALL files** from this folder:
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
7. Click **Commit changes**
8. Go to **Settings → Pages**
9. Under "Branch" select **main**, click **Save**
10. Wait ~1 minute, your app is live at:
    `https://YOUR-USERNAME.github.io/hesco-estimator/`

## Install on Android (Chrome)
1. Open the URL above in Chrome
2. Tap the **3-dot menu → "Add to Home screen"**
3. Tap **Add** — done! Opens like a real app, works offline.

## Install on iPhone (Safari)
1. Open the URL in Safari
2. Tap the **Share button** → **"Add to Home Screen"**
3. Tap **Add**

## Data Safety
- All readings stored in **IndexedDB** — permanent, survives Chrome updates
- Use **"Backup Data"** button inside the app to save a .json file to your phone
- Use **"Restore Backup"** to recover if anything is ever lost
