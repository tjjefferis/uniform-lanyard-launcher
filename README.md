# GitHub Pages Home Screen Launcher

Host the contents of this `github-pages/` folder on **GitHub Pages** so every staff member gets the custom **Malvern Uniform & Lanyard** logo on both **iPhone** (`apple-touch-icon`) and **Android** (native Chrome **Install app** prompt).

## Quick Setup (2 Minutes)

1. **Paste your live Apps Script URL**
   Open `github-pages/index.html` and replace `REPLACE_WITH_YOUR_DEPLOYMENT_ID` in `WEB_APP_URL` with your full `/exec` URL from Apps Script (`Deploy → Manage deployments`).

2. **Publish on GitHub Pages**
   - Create a new **public** GitHub repository (e.g. `uniform-lanyard-launcher`).
   - Upload everything inside `github-pages/` (`index.html`, `manifest.json`, `sw.js`, and the `icons/` folder) to the root of the `main` branch.
   - Go to **Settings → Pages** → under **Build and deployment**, set **Source** to `Deploy from a branch`, choose `main` / `/ (root)`, and click **Save**.
   - After ~30 seconds, your launcher will be live at:
     `https://<your-github-username>.github.io/<repo-name>/`

3. **Share that GitHub Pages link with staff**
   - **Android (Chrome):** Staff see a 1-tap **Install App on Home Screen** button (and `⋮ → Install app`).
   - **iPhone (Safari or Chrome):** Staff tap **Share → Add to Home Screen** and get the crisp Malvern lanyard icon.
   - Tapping the Home Screen icon redirects straight to your live Apps Script `/exec` URL (keeping Malvern Google Workspace sign-in working cleanly).

4. *(Optional)* **Update the browser-tab favicon in Apps Script too**
   In `gas/Code.gs`, update `FAVICON_URL` to point to your hosted icon:
   ```js
   const FAVICON_URL =
     'https://<your-github-username>.github.io/<repo-name>/icons/icon-512.png';
   ```
   Then save and publish a **New version** under **Deploy → Manage deployments**.
