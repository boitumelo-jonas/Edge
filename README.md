# EDGE Trading Hub

A static, browser-based trading journal and performance dashboard.

## Deploy

This project is static: no build command and no server runtime are required.

### Netlify
1. Extract this folder (or upload the ZIP).
2. In Netlify, choose **Add new site → Deploy manually**.
3. Drag the `edge-trading-hub` folder into the deploy area.

### Vercel
1. Extract the ZIP and import the folder/repository into Vercel.
2. Set **Framework Preset** to `Other`.
3. Leave **Build Command** empty.
4. Set **Output Directory** to `.` (the project root).

### GitHub Pages
1. Create a repository and upload the contents of this folder.
2. Open **Settings → Pages**.
3. Choose deployment from the `main` branch and `/ (root)`.

### Any static web host
Upload `index.html` and the accompanying configuration files to the site's public web root.

## Important notes
- The dashboard currently runs in the visitor's browser and stores data in browser storage. Data is not automatically shared between devices or users.
- Users should export regular JSON backups. Clearing browser data can remove locally stored records.
- Tailwind CSS and Chart.js are loaded from public CDNs, so an internet connection is needed for those libraries to load.
- This package does not include user accounts, a database, server-side backups, live broker connectivity, or live market/news feeds.
- Serve the site over HTTPS (the hosting providers above do this automatically).
