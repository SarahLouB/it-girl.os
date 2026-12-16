# THE IT-GIRL OS — iPhone PWA

A private, local-first personal dashboard. No app account, analytics, external fonts, or third-party JavaScript.

## Files
- `index.html` — app
- `manifest.webmanifest` — install metadata and icons
- `sw.js` — offline cache
- `icons/` — app icons

## Publish with GitHub Pages
1. Create a GitHub account if you do not already have one. This is only for hosting; the app does not use GitHub to store your personal entries.
2. Create a new public repository, for example `it-girl-os`.
3. Upload all files and folders from this ZIP to the repository root (not the ZIP itself).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the HTTPS URL it gives you.

## Install on iPhone
1. Open the published HTTPS address in **Safari**.
2. Tap **Share**.
3. Choose **Add to Home Screen**.
4. Keep **Open as Web App** enabled, then tap **Add**.

## Privacy and backups
- App entries are stored in local browser storage on that iPhone.
- There is no login, cloud sync, analytics, or server-side database.
- Use **Sleep & mood → Export my data** to save a JSON backup to Files.
- To restore, use **Import backup**.
- Clearing Safari website data, removing the app, or changing phones can remove locally stored data. Export backups regularly.
- If you update the app files, reopen the app online to receive the new version.

## Important
The app requires an HTTPS host for reliable installation and service-worker offline caching. A home-screen web app is not the same as a native App Store app. This project is intentionally designed to keep personal records on the device.
