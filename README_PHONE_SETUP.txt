# My Vlog Manager — PWA (phone-first)

## Features in this starter
- Daily mini-vlog checklist with completion progress
- Vlog idea bank (add/delete)
- Content planner by platform, date and status
- Performance tracker for views, likes, comments and shares
- JSON backup export/import
- Offline app shell using a service worker

## Important
A PWA must be served from HTTPS (or localhost) to install and use its service worker. This ZIP is the website source; it is not itself an installable APK and is not yet published online.

## Phone-only publishing (GitHub Pages)
1. On your phone, open github.com in Chrome and sign in/create an account.
2. Create a new public repository named `my-vlog-manager`.
3. Upload the four files from this ZIP (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) to the repository root. You may extract the ZIP with your phone's Files app first.
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch; select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the provided `https://...github.io/my-vlog-manager/` link in Chrome.
7. Tap Chrome ⋮ → Install app / Add to Home screen.

## Data and privacy
The app stores data in localStorage on this device/browser. It does not sync between devices or send your entries to a server. Export a JSON backup from More → Export backup. Avoid clearing Chrome site data unless you have a backup.
