# 30-Day Self-Care Challenge — setup

This is an installable Progressive Web App (PWA). It stores checkmarks, edits, custom tasks and rewards in the browser on the device where it is used.

## Important
A PWA must be served from an HTTPS website to be installable. Opening `index.html` directly from a downloaded ZIP is useful for a quick preview, but does not enable the full install/offline features.

## Easiest publishing route (GitHub Pages)
1. On a computer, sign in to GitHub and create a new **public** repository (for example `self-care-30`).
2. Extract this ZIP and upload all five files (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`) to the repository's main/root folder.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. It will show an HTTPS website address.
6. Open that HTTPS address in Chrome on your Android phone.

## Add to Samsung / Android home screen
1. Open the published website in **Chrome**.
2. Tap the three-dot menu (⋮).
3. Choose **Install app** or **Add to Home screen**.
4. Confirm. The Self-Care 30 icon will appear on your home screen.

## Data and privacy
- Progress is stored locally in that browser on that device. It does not sync automatically between devices.
- Use **Export backup** inside the app to save a JSON backup. Use **Import backup** to restore it.
- Clearing browser site data can erase progress, so export a backup occasionally.
- This tracker is a habit checklist, not a medication alarm or medical instruction. Follow your prescriber's exact directions.
